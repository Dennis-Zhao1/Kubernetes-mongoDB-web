# Kubernetes-mongoDB-web
# Kubernetes WebApp + MongoDB on Minikube

A minimal, production‑style **Kubernetes deployment** of a Node.js demo web application backed by **MongoDB**, running on **Minikube (Docker driver)**. The project demonstrates Deployments, Services, ConfigMaps, and Secrets, along with local access via NodePort and `kubectl port-forward`.

---

## Architecture

```
+------------------------+
|        Client          |
|  (browser / curl)      |
+-----------+------------+
            |
   NodePort 30001  (or: kubectl port-forward 3000)
            |
+-----------v------------+
|  webapp-service        |   Service (NodePort)
|  selector: app=webapp  |
+-----------+------------+
            |
+-----------v------------+
|  webapp-deployment     |   Deployment -> Pod -> Container
|  image: nanajanashia/  |
|         k8s-demo-app   |
|  env from: Secret/CM   |
+-----------+------------+
            |
            |  DB_URL (ConfigMap)
            v
+------------------------+
|   mongo-service        |   Service (ClusterIP)
+-----------+------------+
            |
+-----------v------------+
|  mongo-deployment      |   Deployment -> Pod -> Container
|  image: mongo:8.0.14   |
|  root creds from       |
|  Secret (username/pwd) |
+------------------------+
```

---

## Tech Stack

- **Kubernetes**: Deployments, Services (NodePort / ClusterIP), Secrets, ConfigMaps
- **Database**: MongoDB `8.0.14`
- **Web App**: `nanajanashia/k8s-demo-app:v1.0` (Node.js demo)
- **Local Cluster**: Minikube v1.37+ (Kubernetes v1.34+), Docker driver
- **OS**: Ubuntu (WSL2 compatible)

---

## Manifests

This project uses four manifests (filenames may vary in your repo):

- `mongo-secret.yaml` – stores `mongo-user` and `mongo-password`
- `mongo-config.yaml` – stores `mongo-url` (e.g., `mongodb://mongo-service:27017`)
- `mongo.yaml` – MongoDB Deployment + Service (ClusterIP)
- `webapp.yaml` – WebApp Deployment + Service (NodePort 30001)

> **Env conventions**
>
> - **MongoDB container (official image):**
>   - `MONGO_INITDB_ROOT_USERNAME` ← from Secret `mongo-user`
>   - `MONGO_INITDB_ROOT_PASSWORD` ← from Secret `mongo-password`
> - **WebApp (demo image):**
>   - `USER_NAME`  ← from Secret `mongo-user`
>   - `USER_PWD`   ← from Secret `mongo-password`
>   - `DB_URL`     ← from ConfigMap `mongo-url` (e.g., `mongodb://mongo-service:27017`)

---

## Prerequisites

- Docker Engine
- Minikube (Docker driver recommended)
- kubectl

Quick check:
```bash
minikube start --driver=docker
kubectl version --client
```

---

## Deploy

Apply resources in order (Secret → ConfigMap → Mongo → WebApp):
```bash
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-config.yaml
kubectl apply -f mongo.yaml
kubectl apply -f webapp.yaml
```

Verify:
```bash
kubectl get pods -l app=mongo -o wide
kubectl get pods -l app=webapp -o wide
kubectl get svc
kubectl logs -l app=webapp --tail=100
```

---

## Access the App

### Option A: Port-forward (recommended for local dev)
```bash
kubectl port-forward svc/webapp-service 3000:3000
# open http://localhost:3000
```

### Option B: NodePort via Minikube IP
```bash
minikube ip
# e.g., 192.168.49.2
# then open: http://<minikube-ip>:30001
```

### Option C: Helper
```bash
minikube service webapp-service --url
```

---

## Clean Up

```bash
kubectl delete -f webapp.yaml
kubectl delete -f mongo.yaml
kubectl delete -f mongo-config.yaml
kubectl delete -f mongo-secret.yaml
```

---

## Enhancements (Next Steps)

- **Ingress** with NGINX Ingress Controller (TLS termination; friendlier URLs)
- **Persistence**: add a `PersistentVolumeClaim` to mount `/data/db` for MongoDB
- **Health Probes**: `readinessProbe`/`livenessProbe` for both services
- **Helm Chart**: parameterize Secrets/ConfigMaps/ports for different environments
- **CI/CD**: GitHub Actions to validate YAML (`kubectl --dry-run=client`), `kubeval`, or `kubeconform`
- **Observability**: add `metrics-server`, enable app logs collection, basic dashboards

---

## Repository Structure (suggested)

```
kubernetes-demo/
├── README.md
├── k8s/
│   ├── mongo-secret.yaml
│   ├── mongo-config.yaml
│   ├── mongo.yaml
│   └── webapp.yaml
└── .github/workflows/   # optional: CI for lint/validate manifests
```

---

## Quick Resume Bullets

- Containerized and deployed a Node.js web application with **MongoDB** on **Kubernetes (Minikube)** using **Deployments**, **Services** (NodePort/ClusterIP), **ConfigMaps**, and **Secrets** to externalize configuration and credentials.
- Implemented secure configuration via **Kubernetes Secrets** and environment variables; exposed the application through **NodePort** and `kubectl port-forward` for local access; documented a reproducible runbook.
- Troubleshot networking and service discovery issues (selectors/endpoints), ensuring stable app-to-DB connectivity via service DNS (`mongo-service`) and validated with logs and curl checks.
