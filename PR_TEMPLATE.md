# PR Description — SSED AI316B ESE Set A (Online Bookstore on Kubernetes)

**Name:** Devansh Rai
**Roll No:** 2400291520097
**Docker Hub:** adidev001
**Cluster:** Minikube
**Fork URL:** https://github.com/adidev001/SSED-ESE-Set-A

## Summary

Completed SET A — Deployment and Monitoring of an Online Bookstore in Kubernetes:

- Containerized the Node.js backend (Alpine, production dependencies, non-root user) with `prom-client` HTTP metrics and `/metrics` endpoint.
- Built a multi-stage Vite/React frontend image served by Nginx with SPA fallback and `/api/` reverse proxy to `backend-service:3000`.
- Created cloud-agnostic Kubernetes manifests under `k8s/` (namespace, configmap, secret, PVC, deployments, services, ingress).
- Configured Prometheus scraping, a 4-panel Grafana dashboard ("Online Bookstore Monitoring"), and a 5xx-rate Grafana alert rule with a minimum-traffic safeguard.
- Added deployment documentation and verification commands.

## Deployment Details

| Component | Image | Port | Service |
|---|---|---|---|
| Backend | `adidev001/bookstore-backend:latest` | 3000 | `backend-service` (ClusterIP) |
| Frontend | `adidev001/bookstore-frontend:latest` | 80 | `frontend-service` (NodePort 30080) |
| PostgreSQL | `postgres:16-alpine` | 5432 | `postgres-service` (ClusterIP) |
| Prometheus | `prom/prometheus:latest` | 9090 | `prometheus-service` |
| Grafana | `grafana/grafana:latest` | 3000 | `grafana-service` (NodePort 30030) |

## URLs

- Frontend: `http://<MINIKUBE_IP>:30080`
- Backend API via port-forward: `http://localhost:3000/api/books`
- Prometheus: `http://localhost:9090`
- Grafana: `http://localhost:3001` (admin/admin)

## Checklist

### Q1 — Containerization & Kubernetes Deployment (50 Marks)
- [x] Backend Dockerfile (Node 20 Alpine, production deps, non-root `node` user)
- [x] Backend DB connection via `DATABASE_URL` or `DB_HOST`/`DB_PORT`/`DB_NAME`/`DB_USER`/`DB_PASSWORD`
- [x] `/api/books`, `/api/orders`, `/health`, `/metrics` working
- [x] `/metrics` exposes `http_requests_total{method,route,status_code}` and default Node.js process metrics
- [x] Frontend multi-stage Dockerfile (Vite build + Nginx serve)
- [x] Nginx SPA fallback + `/api/` proxy to `backend-service:3000`
- [x] `k8s/namespace.yaml`
- [x] `k8s/configmap.yaml`
- [x] `k8s/secret.yaml` (Base64 encoded)
- [x] `k8s/postgres-pvc.yaml`
- [x] `k8s/postgres-deployment.yaml` & `k8s/postgres-service.yaml`
- [x] `k8s/backend-deployment.yaml` & `k8s/backend-service.yaml` (env, resources, probes)
- [x] `k8s/frontend-deployment.yaml` & `k8s/frontend-service.yaml` (NodePort)
- [x] `k8s/ingress.yaml`

### Q2 — Monitoring, Dashboarding & Alerting (50 Marks)
- [x] Prometheus scrape config for backend service at `/metrics` (target UP)
- [x] PromQL documented: request rate, requests by status code, container CPU
- [x] Grafana dashboard "Online Bookstore Monitoring" importable JSON with 4 panels
- [x] Grafana alert rule: 5xx rate > 5% for 2m with minimum-traffic safeguard
- [x] Safe test script to simulate 5xx and capture firing-alert screenshot

### Documentation & Submission
- [x] Complete README.md
- [x] PR_TEMPLATE.md
- [x] Execution checklist commands
- [ ] Screenshots attached (see README placeholder section)

## Screenshots

- [ ] `kubectl get nodes,pods,svc,pvc -n bookstore`
- [ ] Backend `/api/books` response
- [ ] Frontend UI loaded via NodePort
- [ ] Prometheus targets page showing `bookstore-backend` UP
- [ ] Grafana dashboard "Online Bookstore Monitoring"
- [ ] Grafana alert firing state
- [ ] Docker Hub repositories
