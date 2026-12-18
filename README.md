# Online Bookstore — SSED ESE Set A

Name: Vansh Agarwal  
Roll number: `2400291520272`  
Course: AI316B — SSED ESE Set A

This repository deploys the supplied React/Vite, Node.js/Express, and PostgreSQL application as a local Docker and Kubernetes system.

## Technology stack

- React 18 and Vite
- Node.js 20, Express, and PostgreSQL
- Docker and Docker Compose
- Kubernetes and Minikube
- Prometheus and Grafana

## Repository structure

```text
backend/                 Express API and Dockerfile
frontend/                React/Vite application, Nginx and Dockerfile
k8s/                     Kubernetes application manifests
monitoring/              Prometheus, Grafana and dashboard assets
prometheus/prometheus.yml Standalone Prometheus configuration
evidence/                Screenshot and command evidence index
docker-compose.yml       Local Docker Compose deployment
```

## Architecture

The frontend is served by Nginx on port 80. Nginx proxies `/api`, `/health`, and `/metrics` to the backend ClusterIP Service at `backend.bookstore.svc.cluster.local:3000`. The backend initializes a PostgreSQL `books` table and uses `DATABASE_URL` to connect to `postgres.bookstore.svc.cluster.local:5432`. PostgreSQL data is stored in `postgres-pvc`.

## Prerequisites

- Docker Desktop with Linux containers
- `kubectl`
- `minikube`
- Docker Hub authentication

## Docker images

```text
dockervansh9264/bookstore-frontend:latest
dockervansh9264/bookstore-backend:latest
```

Build and push:

```powershell
docker build -t dockervansh9264/bookstore-backend:latest ./backend
docker push dockervansh9264/bookstore-backend:latest
docker build -t dockervansh9264/bookstore-frontend:latest ./frontend
docker push dockervansh9264/bookstore-frontend:latest
docker image ls dockervansh9264/bookstore-*
```

For Docker Compose:

```powershell
docker compose up --build -d
```

The local Compose frontend is available at `http://localhost:8080`.

## Kubernetes deployment

Start and inspect Minikube:

```powershell
minikube start --driver=docker --memory=4600 --cpus=2
minikube addons enable ingress
kubectl config current-context
kubectl get nodes
```

Load or push Docker images:

```powershell
minikube image load dockervansh9264/bookstore-backend:latest
minikube image load dockervansh9264/bookstore-frontend:latest
```

Apply resources:

```powershell
kubectl apply -f k8s/
kubectl apply -f monitoring/prometheus.yaml
kubectl apply -f monitoring/grafana.yaml
kubectl rollout status deployment/backend -n bookstore
kubectl rollout status deployment/frontend -n bookstore
kubectl get pods,svc,pvc -n bookstore
```

`k8s/02-secret.yaml` contains local assignment credentials in Kubernetes `stringData` form. Replace them with deployment-specific values and use a secret manager before any real environment. Do not commit real production credentials.

## Access

- Frontend NodePort: `http://localhost:30080` (open through `minikube ip`: `http://<MINIKUBE-IP>:30080`)
- Alternative: `minikube service frontend -n bookstore --url`
- Prometheus: `http://<MINIKUBE-IP>:30090`
- Grafana: `http://<MINIKUBE-IP>:30300`
- Grafana local login: `admin / admin` for the initial assignment environment only

API endpoints:

- `GET /api/books`
- `POST /api/books`
- `POST /api/orders`
- `GET /health`
- `GET /metrics`

Example verification:

```powershell
$frontend = "http://localhost:30080"
Invoke-RestMethod "$frontend/health"
Invoke-RestMethod "$frontend/api/books"
Invoke-RestMethod -Method Post -Uri "$frontend/api/orders" -ContentType "application/json" -Body '{"bookIds":[1]}'
Invoke-RestMethod "$frontend/metrics"
```

## Prometheus

Prometheus scrapes `backend.bookstore.svc.cluster.local:3000/metrics` every 15 seconds. Open `/targets` and confirm `bookstore-backend` is `UP`.

Working PromQL:

```promql
sum(rate(http_requests_total[5m]))
```

Returns the aggregate backend HTTP request rate across all labels.

```promql
sum by (status_code) (http_requests_total)
```

Counts requests grouped by status-code label.

```promql
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
```

Returns CPU core usage for containers in the bookstore namespace when the Kubernetes cAdvisor metrics are available. If cAdvisor metrics are unavailable, this query can report no data; backend request metrics remain usable.

## Grafana

Grafana is provisioned with a Prometheus datasource at `http://prometheus.bookstore.svc.cluster.local:9090`. Import `monitoring/grafana/online-bookstore-dashboard.json`.

The exact dashboard title is **Online Bookstore Monitoring** and includes:

1. HTTP Request Rate Over Time
2. HTTP Requests Grouped by Status Code
3. Backend CPU Usage
4. Backend Pod Availability / Readiness

The backend availability panel uses `min(up{job="bookstore-backend"})` as the supported alternative to kube-state-metrics.

## Alert

`monitoring/prometheus.yaml` contains `BookstoreHighHTTP5xxErrorRate`. It evaluates every 15 seconds and fires only after the 5xx percentage is above 5% for 2 minutes. The expression includes `clamp_min(..., 0.001)` so an empty or low-traffic system is not treated as an artificially large 5xx ratio.

## Testing checklist

```powershell
cd frontend
npm ci
npm run build
cd ../backend
npm ci
npm start
cd ..
docker compose config
kubectl apply --dry-run=client -f k8s/
kubectl apply --dry-run=client -f monitoring/
kubectl wait --for=condition=ready pod -l app=backend -n bookstore --timeout=180s
kubectl wait --for=condition=ready pod -l app=frontend -n bookstore --timeout=180s
kubectl get pvc -n bookstore
```

## Troubleshooting

- `ImagePullBackOff`: verify the Docker Hub image exists and `docker login`.
- Backend not ready: inspect `kubectl logs deployment/backend -n bookstore` and PostgreSQL readiness.
- PVC pending: verify Minikube's default StorageClass with `kubectl get storageclass`.
- Frontend cannot call API: verify Nginx proxy and backend DNS resolution.
- Grafana datasource missing: verify `grafana-datasource` ConfigMap and Grafana pod logs.
- Minikube ingress unavailable: use the NodePort service on port 30080.

## Cleanup

```powershell
kubectl delete namespace bookstore
minikube stop
docker compose down
```

Do not use destructive Docker prune or Kubernetes cluster-reset commands.

## Evidence

Genuine commands and screenshots must be saved under `evidence/`. The index at `evidence/README.md` lists required evidence. Never substitute fabricated screenshots or test output.
