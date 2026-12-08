# Architecture

This page shows the platform at three levels: who uses it, what runs inside it, and where it runs.

## Who uses it

```mermaid
flowchart LR
  scientist["Data scientist<br/>trains and registers models"]
  client["API client<br/>an app that asks for predictions"]
  admin["Platform admin<br/>runs and watches the platform"]
  platform["AI Platform Lab"]
  data[("Fashion-MNIST<br/>public dataset")]
  scientist --> platform
  client -->|"HTTPS with a token"| platform
  admin --> platform
  platform -->|downloads| data
```

A data scientist trains a model and registers it. An API client, such as another app, sends images and gets predictions
back. An admin starts the platform and watches its dashboards.

## What runs inside it

```mermaid
flowchart TB
  user["You or an API client"]
  subgraph vm["Lima VM, Docker Compose"]
    nginx["nginx<br/>HTTPS front door"]
    keycloak["Keycloak<br/>sign-in and tokens"]
    postgres[("Postgres<br/>Keycloak data")]
    mlflow["MLflow<br/>runs and models"]
    api["Model service<br/>FastAPI"]
    grafana["Grafana<br/>dashboards"]
    training["Training job<br/>PyTorch on CPU"]
    prometheus["Prometheus<br/>metrics"]
  end
  user -->|HTTPS| nginx
  nginx --> keycloak
  nginx --> mlflow
  nginx --> api
  nginx --> grafana
  keycloak --> postgres
  training -->|logs runs, registers the model| mlflow
  api -->|loads the latest model| mlflow
  api -->|gets token signing keys| keycloak
  prometheus -->|scrapes metrics| api
  grafana -->|reads| prometheus
```

- nginx is the only way in. It serves HTTPS and passes each request to the right service.
- Keycloak signs users in and issues tokens. It keeps its data in Postgres.
- The training job trains a PyTorch model on CPU, logs the run to MLflow and registers the model.
- The model service loads the latest registered model. It accepts a request only if the request carries a valid
  Keycloak token.
- Prometheus collects metrics from the model service. Grafana shows them on dashboards.

## Where it runs

```mermaid
flowchart LR
  subgraph mac["Your Mac"]
    ansible["Ansible playbook<br/>from the infra repo"]
    browser["Browser<br/>trusts the mkcert certificate"]
    subgraph vm["Lima VM, Ubuntu 24.04"]
      compose["Docker Compose<br/>all services"]
      kind["kind cluster<br/>model service on Kubernetes"]
    end
  end
  server["Cloud server<br/>later"]
  ansible -->|SSH| compose
  ansible -.->|"same playbook, later"| server
  browser -->|HTTPS| compose
```

Today everything runs in one Lima VM on a Mac. An Ansible playbook in the `infra` repo sets up the VM. Later, the same
playbook will set up a cloud server, so local and cloud run the same way.

mkcert makes a certificate that the Mac's browser trusts, so local HTTPS works without warnings.

The model service also runs in a kind cluster inside the VM. That shows the same service deployed to Kubernetes with
plain manifests.

## Design choices

- **One Ansible playbook for every environment.** The local VM and a later cloud server are set up the same way, so
  what works locally works on the server.
- **nginx as the only entry point.** One place handles HTTPS. No other service is reachable from outside the VM.
- **Tokens for machines.** API clients use the Keycloak client-credentials flow. Each client gets its own ID and secret,
  and the model service checks every token.
- **Secrets in Ansible Vault.** Passwords sit in git, encrypted. The vault password stays in the Mac's Keychain, and
  the same playbook reads the secrets locally and on a server.

[How the infra repo is built](how-infra-is-built.md) goes through each file, why it is built that way, and the
official docs it follows.
