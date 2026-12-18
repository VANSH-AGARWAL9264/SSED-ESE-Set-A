# Evidence Index

Capture the following genuine artifacts after deployment:

- Docker image list and Docker Hub repositories
- `kubectl get pods,svc,pvc -n bookstore`
- Frontend catalogue and successful demo order
- `GET /health`, `GET /api/books`, `POST /api/orders`, and `/metrics`
- Prometheus target status and three PromQL results
- Grafana datasource and `Online Bookstore Monitoring` dashboard
- Prometheus alert rule and evaluation status

## Verified command evidence

- Frontend production build: PASS (`vite v5.4.21`, 30 modules transformed)
- Docker image builds: PASS
- Docker Hub pushes: PASS
- Docker Compose stack: PASS (`db` healthy, backend and frontend running)
- Backend `/health`: PASS (`{"status":"ok"}`)
- Frontend `/api/books`: PASS (2 starter books returned)
- Demo order: PASS (`Demo order accepted`, order ID generated)
- Direct backend `/metrics`: PASS (`http_requests_total` and `process_cpu_*` lines returned)
- Kubernetes Minikube startup: BLOCKED while downloading/preloading Kubernetes and the stale kubeconfig lacked certificates
- Kubernetes resource application: BLOCKED because the cluster never produced certificates; manifests remain ready for apply
