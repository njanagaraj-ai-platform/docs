% The PDF template numbers chapters 0.1, 0.2 by default. This makes them 1, 2. It must stay above the first heading.
```{raw:latex}
\renewcommand{\thesection}{\arabic{section}}
```

# What AI Platform Lab is

AI Platform Lab is a small AI platform built as code. It trains an image model, tracks every training run, and serves
the model through an API that only signed-in clients can call.

Everything runs on one laptop for now. The same setup can move to a cloud server later.

## The parts

| Part | Repo | What it does |
|---|---|---|
| Shared services | `infra` | nginx, Keycloak, MLflow, Prometheus and Grafana, set up by Ansible in a Lima VM |
| Training | `training` | Trains a small PyTorch model on Fashion-MNIST and logs each run to MLflow |
| Model service | `model-service` | Serves the latest model with FastAPI and accepts only Keycloak tokens |
| Handbook | `handbook` | This handbook |

The platform uses only public data. The model learns from
[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist), a public set of small clothing images.

## Status

The design is in [Architecture](architecture.md), and [How the infra repo is built](how-infra-is-built.md) explains
each file. The parts are being built one at a time.
