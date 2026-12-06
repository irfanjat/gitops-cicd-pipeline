# End-to-End GitOps CI/CD Pipeline

> A GitOps delivery pipeline where a `git push` triggers tests, builds and publishes a container image, updates a separate Kubernetes configuration repository, and lets ArgoCD reconcile the cluster.

[![CI Pipeline](https://github.com/irfanjat/gitops-cicd-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/irfanjat/gitops-cicd-pipeline/actions/workflows/ci.yml)

## Overview

This repository contains the application, tests, Dockerfile and CI workflow for a small Flask service. Deployment state lives in a second repository, [gitops-cicd-pipeline-config](https://github.com/irfanjat/gitops-cicd-pipeline-config). The CI workflow never runs `kubectl apply`; it only updates the image tag in Git, and ArgoCD owns the cluster reconciliation.

The example is intentionally small so the delivery mechanics are easy to inspect and reproduce.

## Architecture

```mermaid
flowchart TD
    Dev[Developer pushes to main] --> CI[GitHub Actions CI]

    subgraph CIJobs[CI jobs in .github/workflows/ci.yml]
        T[test<br/>pytest on Python 3.12]
        B[build-and-push<br/>Docker build and GHCR push]
        U[update-config<br/>commit new image SHA]
        T --> B --> U
    end

    CI --> CIJobs
    B --> GHCR[(GHCR<br/>ghcr.io/irfanjat/myapp)]
    U --> Config[gitops-cicd-pipeline-config<br/>k8s/deployment.yaml]

    Config --> Argo[ArgoCD<br/>watches config repo]
    Argo --> K8s[Kubernetes cluster<br/>namespace: myapp]
    GHCR --> K8s
```

## CI/CD Flow

1. A push to `main` (or a pull request targeting `main`) runs the `test` job.
2. On `main`, `build-and-push` builds the image and pushes two tags to GHCR:
   - `ghcr.io/irfanjat/myapp:latest`
   - `ghcr.io/irfanjat/myapp:<full-git-sha>`
3. `update-config` checks out the config repository with a personal access token, replaces the image line in `k8s/deployment.yaml` with the new SHA tag, and commits as `github-actions[bot]`.
4. ArgoCD detects the config commit and applies the manifests. The `myapp` Deployment runs two replicas with readiness and liveness probes on `/health`.

## Tech Stack

| Tool | Role |
|------|------|
| Python 3.12 / Flask 3 | HTTP service with `/` and `/health` endpoints |
| pytest 8 | Three tests covering both endpoints |
| Docker | `python:3.12-slim` image |
| GitHub Actions | Test, build, push and config-repo update |
| GHCR | Container registry, images tagged with the commit SHA |
| Kubernetes | Deployment (2 replicas) and ClusterIP Service |
| ArgoCD | GitOps controller watching the config repository |

## Prerequisites

- Python 3.12 and `pip`
- Docker (optional, for local container testing)
- For deployment: a Kubernetes cluster, `kubectl`, and ArgoCD
- Repository secret `CONFIG_REPO_PAT`: a token with write access to `irfanjat/gitops-cicd-pipeline-config`
- The workflow uses the built-in `GITHUB_TOKEN` for GHCR with `packages: write`.

## Quick Start

```bash
git clone https://github.com/irfanjat/gitops-cicd-pipeline.git
cd gitops-cicd-pipeline

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

pytest test_app.py -v
python app.py
```

The app listens on `http://localhost:5000`.

```bash
curl http://localhost:5000/
# {"message":"Hello from myapp!","status":"running","version":"2.0.0"}

curl http://localhost:5000/health
# {"status":"healthy"}
```

`APP_VERSION` can be set to override the reported version.

Build and run the container locally:

```bash
docker build -t myapp:local .
docker run --rm -p 5000:5000 myapp:local
```

## Repository Structure

```text
gitops-cicd-pipeline/
├── .github/workflows/ci.yml   # test -> build-and-push -> update-config
├── app.py                     # Flask application
├── test_app.py                # pytest test suite
├── requirements.txt           # flask, pytest
├── Dockerfile                 # python:3.12-slim image
├── .dockerignore
└── README.md
```

The companion configuration repository:

```text
gitops-cicd-pipeline-config/
├── k8s/
│   ├── namespace.yaml         # namespace: myapp
│   ├── deployment.yaml        # 2 replicas, probes, resource limits
│   └── service.yaml           # ClusterIP, port 80 -> 5000
└── argocd-app.yaml            # ArgoCD Application
```

## Deploying on Your Own Cluster

The config repository includes an ArgoCD `Application` at `argocd-app.yaml`. Install ArgoCD and apply that manifest after your cluster is reachable:

```bash
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo

# Register the application
kubectl apply -f https://raw.githubusercontent.com/irfanjat/gitops-cicd-pipeline-config/main/argocd-app.yaml

# Inspect the sync
kubectl get pods -n myapp
kubectl get application -n argocd myapp
```

If you prefer the CLI:

```bash
argocd app get myapp
argocd app sync myapp
```

## Verification

```bash
pytest test_app.py -v
docker build -t myapp:test .
docker run --rm myapp:test python -m pytest test_app.py -q   # tests inside the image
```

Manifests can be rendered/validated without applying:

```bash
kubectl apply --dry-run=client -f k8s/
```

## Design Notes

- **Immutable deployment tags.** CI writes the full commit SHA into `deployment.yaml`, so a running pod can be traced to an exact revision. `latest` is also pushed for convenience but is not used by the manifest.
- **Separate config repository.** Scaling or resource changes do not rebuild the application, and every cluster change is recorded as a Git commit.
- **Health-gated rollout.** Kubernetes replaces pods only after new pods pass the `/health` readiness probe.
- **ArgoCD self-heal.** The Application enables `prune` and `selfHeal`, so manual drift is reverted.

## Limitations

- The pipeline depends on `CONFIG_REPO_PAT`; the `update-config` job fails without it.
- The repository does not provision a cluster or install ArgoCD automatically.
- There is no staging environment, approval gate, image signing, or vulnerability scan in this pipeline.
- GHCR package visibility and retention are repository/account settings, not managed here.
- ArgoCD polling interval and installed version depend on your ArgoCD deployment; this repo does not pin them.

## Author

Irfan Ali — [github.com/irfanjat](https://github.com/irfanjat)
