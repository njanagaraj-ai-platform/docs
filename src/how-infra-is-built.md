# How the infra repo is built

This page goes through [the infra repo](https://github.com/njanagaraj-ai-platform/infra) one part at a time. For each
part it names the files, says what they do and why they are built that way, and links the official docs they follow.
The last section lists the gaps we know about.

## The VM

`lima/platform.yaml` describes the VM. Lima starts it on the Mac from Ubuntu 24.04, with 4 CPUs, 8 GiB of memory and a
40 GiB disk. Lima runs a real Ubuntu server, so the playbook sets up the VM the same way it will set up a cloud server.

- `mounts: []` shares no Mac folders with the VM. mkcert's root key sits in your home folder on the Mac, and the VM
  can't see it. See [Filesystem mounts](https://lima-vm.io/docs/config/mount/).
- `containerd` is off. The playbook installs Docker, as it would on a server.
- `portForwards` sends port 8443 in the VM to 127.0.0.1:8443 on the Mac, and a catch-all rule ignores every other
  port. nginx is the only way in. macOS lets only root use ports below 1024 on 127.0.0.1, so the lab uses 8443 instead
  of 443. See [Port forwarding](https://lima-vm.io/docs/config/port/).
- The catch-all rule sets `guestIPMustBeZero: false`. Since Lima 2.0, a rule for guest address 0.0.0.0 otherwise
  matches only ports bound to 0.0.0.0, and Lima would still forward a port bound to 127.0.0.1 in the VM.
- Lima copies the file when it creates the VM. To change a VM that already exists, stop it, make the same change with
  `limactl edit platform`, then start it.

## Ansible

Ansible runs on the Mac and sets up the VM over SSH. The VM needs only SSH and Python, which Ubuntu already has.

| File | What it does |
|---|---|
| `ansible.cfg` | Points Ansible at the inventory and at the vault password script |
| `inventory/hosts.yml` | Lists the one host, `lima-platform`, in the group `local`. It uses the SSH settings Lima writes to `~/.lima/platform/ssh.config` |
| `site.yml` | The playbook. It runs the `docker`, `nginx` and `postgres` roles, in that order |
| `requirements.yml` | Pins the `community.docker` collection, which the roles use to run Docker Compose |
| `roles/` | One role per service. Each role holds its tasks, its defaults and the files it deploys |

Ansible reads `ansible.cfg` from the folder you run it in, so run every command from `infra/`. A second run with no
changes reports `changed=0`, and `--check --diff` shows what a run would change without changing it.

Docs: [the configuration file](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html#the-configuration-file),
[inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html),
[roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html),
[installing collections](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html),
[check mode and diff mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html).

## Docker

`roles/docker/tasks/main.yml` follows
[Docker's install guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/), one task per step:

1. Remove `docker.io`, `docker-compose-v2` and the other Ubuntu packages that the guide calls unofficial.
2. Add Docker's apt repository and its signing key, with
   [`deb822_repository`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/deb822_repository_module.html).
3. Install `docker-ce`, `docker-ce-cli`, `containerd.io` and the Buildx and Compose plugins.
4. Start Docker, and start it at every boot.

## nginx

nginx is the only way in. It serves HTTPS on 127.0.0.1:8443. As services arrive, it passes each request to the right
container on the `platform` Docker network. The role is in `roles/nginx/`: the Compose file, the config in
`files/conf.d/` and the test page are in `files/`.

- The image is `nginxinc/nginx-unprivileged`, pinned by digest. It is NGINX's own image that runs nginx as a normal
  user, and the digest stops the image changing under the same tag. See
  [docker-nginx-unprivileged](https://github.com/nginx/docker-nginx-unprivileged).
- The container has a read-only filesystem, a `tmpfs` for `/tmp`, no Linux capabilities and `no-new-privileges`. A
  compromised nginx can't change its own files or gain privileges. See the
  [Compose container spec](https://docs.docker.com/reference/compose-file/container-spec/).
- mkcert makes the certificate on the Mac, for `localhost`, `auth.localhost`, `mlflow.localhost`, `grafana.localhost`
  and `api.localhost`. The browser trusts it, so HTTPS works without warnings, and only the site certificate and key
  go to the VM. `*.localhost` names always point to your own machine. See
  [mkcert](https://github.com/FiloSottile/mkcert) and [RFC 6761, section 6.3](https://www.rfc-editor.org/rfc/rfc6761.html#section-6.3).
- The config and certificates are mounted as folders, not single files. Ansible replaces a changed file with a new
  one, and a single-file mount would keep showing the old one.
- A changed config or certificate reloads nginx instead of restarting it. A reload keeps serving while nginx swaps in
  the new config. See [nginx's beginner's guide](https://nginx.org/en/docs/beginners_guide.html).
- Every run checks the config with `nginx -t` in a throwaway container, before Compose starts nginx. The beginner's
  guide says nginx rolls back a reload with a broken config and carries on, so a mistake would go unnoticed. A check
  inside a [handler](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html) would
  run only when a file changes, so the retry of a failed run would pass. The check uses
  [`docker_compose_v2_run`](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_run_module.html).
- The role deletes any config in `conf.d` that it no longer has. `copy` never deletes files, and nginx loads every
  file in `conf.d`.
- `conf.d/http.conf` holds the settings every server shares: the certificate, the TLS session cache, Docker's DNS
  server and the forwarded headers. Each service then has a short file with its name and paths, such as `auth.conf`
  for Keycloak. The TLS session cache lets returning clients skip the full handshake. See
  [Configuring HTTPS servers](https://nginx.org/en/docs/http/configuring_https_servers.html).
- The test page's server is the `default_server`. A request for a name no server has lands there, not on Keycloak.
  Keycloak's reverse proxy guide warns against making Keycloak the default when services share one certificate.
- `proxy_pass` uses a variable, so nginx looks the service's container up on each request, through Docker's DNS server
  at 127.0.0.11. nginx then starts and passes its config check while a service is down, and answers 502 for that
  service only. With a plain name, nginx would refuse to start. See
  [`proxy_pass`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass) and
  [`resolver`](https://nginx.org/en/docs/http/ngx_http_core_module.html#resolver).
- nginx overwrites the `X-Forwarded-*` headers instead of appending to them, and drops other headers that name a
  client, such as `X-Real-IP`. A client can't forge them. Keycloak's
  [reverse proxy guide](https://www.keycloak.org/server/reverseproxy) lists these headers.
- A health check runs in the container, and the playbook waits for it, so a run fails if nginx doesn't answer. See
  [`healthcheck`](https://docs.docker.com/reference/compose-file/workload-spec/#healthcheck) and
  [`docker_compose_v2`](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_module.html).

NGINX also publishes an Ansible role, but it installs nginx as a package on the server. Every service here runs as a
container on the `platform` network, so nginx does too, and reaches the other services by name.

## Postgres

Postgres holds Keycloak's data, and later MLflow's. The role is in `roles/postgres/`, and it follows the
[Postgres image docs](https://hub.docker.com/_/postgres).

- The image is `postgres:18.7-alpine`, pinned by digest.
- It runs as the image's `postgres` user, uid 70, from the start, instead of starting as root and switching. The image
  docs cover this under "Arbitrary --user Notes".
- It has a read-only filesystem, with a `tmpfs` for `/tmp` and for `/var/run/postgresql`, where it keeps its socket.
  It has no Linux capabilities and `no-new-privileges`.
- It publishes no port. Other containers reach it at `postgres:5432` on the `platform` network. nginx's Compose project
  creates that network, so Postgres joins it as `external`. See
  [networks](https://docs.docker.com/reference/compose-file/networks/).
- Its data is in a Docker volume at `/var/lib/postgresql`, the folder the image docs name from Postgres 18 on.
- The password reaches Postgres as a [Compose secret](https://docs.docker.com/compose/how-tos/use-secrets/), a file at
  `/run/secrets/postgres_password`. The image reads it through `POSTGRES_PASSWORD_FILE`, as its "Docker Secrets"
  section describes.
- The health check runs [`pg_isready`](https://www.postgresql.org/docs/18/app-pg-isready.html) over TCP. While the
  image creates the database, a temporary server listens only on the socket, so a socket check could pass too early.
- Postgres reads the password only on the first start, when it creates the database. To change it later, use
  [`ALTER ROLE`](https://www.postgresql.org/docs/18/sql-alterrole.html) as well as the vault.
- Each service gets its own login role and a database that role owns, so it can't reach another service's data.
  `postgres_databases` in `vars.yml` lists them. The image creates only the superuser, so the role runs `psql` in the
  container with
  [`docker_compose_v2_exec`](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_exec_module.html).
  The SQL goes in on stdin, so the password doesn't show in a process list. It checks before it creates, so a second
  run changes nothing.

## Keycloak

Keycloak signs people and programs in. It runs at `https://auth.localhost:8443`, behind nginx, and keeps its data in
Postgres. The role is in `roles/keycloak/`. It follows Keycloak's guides on
[containers](https://www.keycloak.org/server/containers),
[reverse proxies](https://www.keycloak.org/server/reverseproxy) and [the hostname](https://www.keycloak.org/server/hostname).

- Keycloak runs in production mode, with `start`. The container guide says `start-dev` has insecure defaults.
- The role builds its own image from `quay.io/keycloak/keycloak:26.8.2`, pinned by digest. The Dockerfile runs
  `kc.sh build` with the build-time options: Postgres as the database, and health checks on. The container then runs
  `start --optimized`, which skips that build. This is what the container guide recommends. Without it, Keycloak
  would rebuild itself at every start, which is slower and needs a writable filesystem.
- Compose builds the image on every run, with `build: always`. Docker's cache makes that quick, and the task reports
  a change only when the image changes.
- It runs as the image's `keycloak` user, uid 1000 in group root. Its filesystem is read-only, with a `tmpfs` for
  `/tmp` and one for `/opt/keycloak/data`, where Keycloak writes transaction logs and temporary files. Without the
  second one, each start waited 30 seconds longer. It has no Linux capabilities and `no-new-privileges`.
- Memory is capped at 1 GiB. The JVM's heap grows to 70% of the container's memory, so the container guide says to
  always set a limit.
- `KC_HOSTNAME` is the full URL, `https://auth.localhost:8443`. Keycloak builds every link and token issuer from it,
  never from a request's headers, so a forged `Host` header can't change them.
- nginx ends TLS and sends plain HTTP to Keycloak's port 8080, over the `platform` network. The reverse proxy guide
  calls this edge termination. `KC_PROXY_HEADERS=xforwarded` lets Keycloak read nginx's `X-Forwarded-*` headers, to
  learn the client's address and that the request came over HTTPS.
- nginx passes only the paths the guide says to expose: `/realms/`, `/resources/` and `/.well-known/`. It also passes
  `/admin/`, the admin console, and doesn't block `/realms/master/`, where admins sign in. The guide says to keep both
  internal. Locally they are, because nginx listens only on the Mac. `/health` and `/metrics` stay on Keycloak's
  management port, 9000, which nginx never reaches.
- The database and admin passwords reach Keycloak in a config file, mounted as a Compose secret at
  `/run/secrets/keycloak.conf`. Keycloak reads options from this file as well as from the environment, so the
  passwords stay out of `docker inspect`. See [configuring Keycloak](https://www.keycloak.org/server/configuration).
  The file is `root:root 0440` on the host, so only root there can read it.
- The health check asks for `/health/ready` on port 9000. The image has no curl, so the check uses bash's `/dev/tcp`,
  as the [health guide](https://www.keycloak.org/observability/health) shows.
- Keycloak creates the `admin` user on its first start, from the bootstrap admin options. Later starts leave it alone.

## Secrets

```mermaid
flowchart LR
  keychain["Mac Keychain<br/>vault password"]
  script["vault-pass-client.sh"]
  vault[("vault.yml<br/>encrypted, in git")]
  ansible["ansible-playbook"]
  file["Secret files on the VM<br/>root and the container's group only"]
  postgres["Postgres container<br/>/run/secrets/postgres_password"]
  keycloak["Keycloak container<br/>/run/secrets/keycloak.conf"]
  keychain --> script --> ansible
  vault --> ansible
  ansible -->|"writes them, with no_log"| file
  file -->|"Compose secret"| postgres
  file -->|"Compose secret"| keycloak
```

- Secrets live in `inventory/group_vars/local/vault.yml`, encrypted with
  [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html). Only encrypted secrets go in
  git.
- Each secret's name starts with `vault_`. `vars.yml` next to it maps each one to the name the roles use, so you can
  search for a variable without decrypting anything. This is the layout the
  [Ansible tips](https://docs.ansible.com/projects/ansible/latest/tips_tricks/ansible_tips_tricks.html#keep-vaulted-variables-safely-visible)
  suggest.
- `ansible.cfg` sets `vault_password_file` to `vault-pass-client.sh`. Ansible runs the script on every command and
  uses what it prints as the vault password. The script reads it from the Keychain item `ai-platform-lab-vault`. See
  [vault password client scripts](https://docs.ansible.com/projects/ansible/latest/vault_guide/vault_managing_passwords.html#storing-passwords-in-third-party-tools-with-vault-password-client-scripts).
- Tasks that handle a secret set `no_log`, so `-v` and `--diff` don't print it. See the
  [Ansible FAQ](https://docs.ansible.com/projects/ansible/latest/reference_appendices/faq.html).
- CI has no Keychain, so it gives Ansible a dummy password. ansible-lint's syntax check doesn't decrypt the vault, so
  CI never needs the real one.
- A fresh clone can't decrypt the vault file. Make your own: delete it, then run `ansible-vault create` on the same
  path.

The plan first kept secrets in a git-ignored `.env` file, with SOPS planned for the server. A `.env` file has to be
copied to each machine by hand, and SOPS would be a second tool for the same job. A Vault file sits in git, encrypted,
and the same playbook reads it everywhere. A cloud server will get its own group folder with its own Vault file and
its own passwords, as in the
[sample Ansible setup](https://docs.ansible.com/projects/ansible/latest/tips_tricks/sample_setup.html).

## Checks

[pre-commit](https://pre-commit.com/) runs these before each commit, and CI runs them again on every push and pull
request. Each hook is pinned to a commit SHA, and KICS to an image digest.

| Tool | What it checks |
|---|---|
| [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) | Whitespace, YAML syntax, merge markers, large files and private keys |
| [yamllint](https://yamllint.readthedocs.io/en/stable/) | YAML style, in strict mode |
| [gitleaks](https://github.com/gitleaks/gitleaks) | Secrets in each commit. CI also scans the whole git history |
| [ansible-lint](https://docs.ansible.com/projects/lint/) | Ansible syntax and good practice |
| [zizmor](https://docs.zizmor.sh/) | Security problems in the workflows and the Dependabot config |
| [KICS](https://docs.kics.io/latest/running-kics/) | Security problems in the Ansible and Compose files |

KICS has two rules switched off, each with a comment that says why:

- One wants `no_log` for every task in `ansible.cfg`, which would hide all output. Tasks that handle secrets set
  `no_log` themselves instead.
- [Shared Volumes Between Containers](https://docs.kics.io/latest/queries/dockercompose-queries/8c978947-0ff6-485c-b0c2-0bfca6026466/)
  flags the Postgres volume, although only one service uses it. KICS's line and block ignore comments have no effect
  on Compose files, so the Postgres Compose file switches off that one rule. KICS still checks the rest of the file.

The CI workflow's token is read-only, and every action is pinned to a commit SHA, as GitHub's
[secure use guide](https://docs.github.com/en/actions/reference/security/secure-use) and
[GITHUB_TOKEN guide](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token) advise.

Dependabot checks the actions and the Compose images every week. It waits 7 days before it proposes a new release, so a
hijacked release is likely caught first. Security updates don't wait. See the
[Dependabot options](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).
GitHub's [push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) also
blocks a push that contains a known type of secret.

## Known gaps

- On a VM that already had Ubuntu's `docker.io`, removing it left `docker.socket` marked as running with no socket
  file, and Docker failed to start. `systemctl restart docker.socket` fixed it once. A fresh VM or server never has
  `docker.io`, so the role doesn't handle it.
- When the nginx config check fails, the broken file stays on the VM until you fix it. nginx keeps serving the last good
  config, but it would fail to start if the VM rebooted first. Checking a staged copy before it replaces the live one
  would close this.
- Changing a password in the vault doesn't change it where it is already set. Postgres's superuser and each
  service's role need `ALTER ROLE` as well, and Keycloak's `admin` needs a change in Keycloak.
- nginx sends plain HTTP to Keycloak. Keycloak's reverse proxy guide prefers re-encrypt, where nginx opens a second
  TLS connection to Keycloak, which needs a second certificate. Here the hop never leaves the VM, and Keycloak
  publishes no port. Revisit this for the cloud server.
- Any container on the `platform` network can reach Keycloak directly and set its own `X-Forwarded-*` headers. The
  reverse proxy guide suggests letting Keycloak accept connections only from the proxy.
- `admin` is Keycloak's temporary bootstrap admin. Keycloak suggests making a permanent admin and deleting the
  temporary one. The realm file planned next can do that.
