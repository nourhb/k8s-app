# k8s-app — Kubernetes Deployment Demo with CI/CD

## Screenshots

![k8s-app manifests overview](screenshots/overview.png)
![k8s-app overview on mobile](screenshots/mobile.png)

Overview of the real manifests and pipeline in this repository. This is an infrastructure demo with no web interface of its own, so the screenshots show a summary page built from the files in the repo.


Demo project showing how to containerize a web app, push it to Docker Hub with Jenkins, and deploy it on Kubernetes with an Ingress.

## Contents

| File | Purpose |
|---|---|
| `Dockerfile` | Builds an `nginx` image serving the static site |
| `Jenkinsfile` | CI/CD pipeline: clone → build image (`nourhb/web-app:latest`) → login to Docker Hub → push |
| `deployment.yaml` | Kubernetes Deployment (3 replicas of nginx) |
| `service.yaml` | ClusterIP Service exposing port 80 |
| `web-ingress.yaml` | NGINX Ingress routing `myapp.local` → the Service |

## Deploy

```bash
# Build the image
docker build -t nourhb/web-app:latest .

# Apply Kubernetes manifests
kubectl apply -f deployment.yaml -f service.yaml -f web-ingress.yaml

# Check
kubectl get pods,svc,ingress
```

## Prerequisites

- Docker, a Kubernetes cluster (minikube/kind/etc.) with an NGINX Ingress controller
- Jenkins with Docker Hub credentials stored under the `dockerhub` credentials ID (for the pipeline)

---
Author: Nour el Houda Bouajila (https://github.com/Nourhb)
