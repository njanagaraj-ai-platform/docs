# AI Platform Lab

AI Platform Lab is a small AI platform built as code. It trains an image model, tracks every training run, and serves
the model through an API that only signed-in clients can call.

Everything runs on one laptop for now. The same setup can move to a cloud server later.

## The parts

| Part | Repo | What it does |
|---|---|---|
| Shared services | `infra` | nginx, Keycloak, MLflow, Prometheus and Grafana, set up by Ansible in a Lima VM |
| Training | `training` | Trains a small PyTorch model on Fashion-MNIST and logs each run to MLflow |
| Model service | `model-service` | Serves the latest model with FastAPI and accepts only Keycloak tokens |
| Handbook | `handbook` | This site |

The platform uses only public data. The model learns from
[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist), a public set of small clothing images.

## Status

The design is on the [architecture page](architecture.md). The parts are being built one at a time.
