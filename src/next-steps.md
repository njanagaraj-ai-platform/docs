# Next steps

The platform does its core job today: it trains a model, tracks it, and serves it to signed-in programs. This page
lists what comes next, from the parts already planned to the ones parked for later.

## Before the interviews

These two finish the platform's first version. Each has an issue:

- **Prometheus and Grafana**, in the infra repo
  ([infra#6](https://github.com/njanagaraj-ai-platform/infra/issues/6),
  [infra#5](https://github.com/njanagaraj-ai-platform/infra/issues/5)). Prometheus collects metrics from the model
  service and nginx, and deletes them after a set time. Grafana shows them on dashboards, and admins sign
  in to it through Keycloak.
- **The model service on Kubernetes**, in a local kind cluster with plain manifests
  ([model-service#3](https://github.com/njanagaraj-ai-platform/model-service/issues/3)). The same image runs there.

## Gaps in what exists

- **Log limits.** Docker keeps container logs with no size limit. The infra playbook should set one for every
  container, as [Data protection](data-protection.md) explains.
- **New model versions.** The model service loads the newest version only when it starts, so a new version needs a
  restart. It could check MLflow for a newer version now and then, or MLflow aliases could name the version to serve.
- **MLflow has no sign-in.** It is safe locally, because nginx listens only on the Mac. On a server it needs Tailscale
  or a sign-in in front of it.
- [How the infra repo is built](how-infra-is-built.md#known-gaps) lists the smaller gaps in the infra repo.

## Parked

These wait until the planned parts are done. Each adds something a real platform team would need:

| Part | What it would add |
|---|---|
| A cloud server | The same playbook on a small Hetzner server, with its own vault file. Only port 443 is public |
| Terraform | Creates the server, its firewall and its DNS records as code |
| DNS | Real names, and a public certificate in place of mkcert's |
| Tailscale | Admin pages, such as Keycloak's console and MLflow, and SSH reachable only over a private network |
| kubeadm | A Kubernetes cluster built by hand, in place of kind |
| ArgoCD | Deploys the Kubernetes manifests from git |
| JupyterHub | Notebooks for data scientists, signed in through Keycloak |
| Airflow | Runs training on a schedule |
| Loki | Collects every service's logs in one place, with a time limit, and shows them in Grafana |
| GPUs | Train bigger models faster. Serving this small model stays on CPU |
