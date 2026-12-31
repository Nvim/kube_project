# Kubernetes manifests

`kubectl` does not recurse into subdirectories, so apply each directory explicitly.

## Deploy

Install the tools with `mise install`. Load the images as described in the main README.

```bash
kubectl apply -f manifests/namespaces.yaml

sops -d manifests/backend/backend-secret.env \
  | kubectl create secret generic backend-secret -n todolist --from-env-file=/dev/stdin --dry-run=client -o yaml \
  | kubectl apply -f -
sops -d manifests/database/postgres-secret.env \
  | kubectl create secret generic postgres-secret -n db --from-env-file=/dev/stdin --dry-run=client -o yaml \
  | kubectl apply -f -

kubectl apply -f manifests/backend -f manifests/frontend -f manifests/database
```

## Monitoring

Install the chart, then apply the ServiceMonitor, alert rules and dashboard ConfigMap.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --version 96.14.1 --wait
kubectl apply -f manifests/monitoring
```

Grafana loads the dashboard from `manifests/monitoring/grafana-dashboard.yaml`. Port-forward both UIs and read the Grafana admin password.

```bash
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090
kubectl get secret prometheus-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

## Initialize the database

Wait for the postgres pod in namespace `db` to be ready.

```bash
kubectl cp resources/init_db.py <pod-backend>:/tmp/init_db.py -n todolist
kubectl exec -it <pod-backend> -n todolist -- python3 /tmp/init_db.py
```

## Secrets

Secret values are encrypted with SOPS. Decryption uses the age key at `~/.config/sops/age/keys.txt`, which is not in the repository.

Edit values with `sops manifests/backend/backend-secret.env`. Do not decrypt in place.

`DB_USER` and `DB_PASSWORD` must match `POSTGRES_USER` and `POSTGRES_PASSWORD` in `postgres-secret.env`.

## Technical choices

- Raw Kubernetes manifests; no Terraform or OpenTofu; no Helm chart for the application.
- Minikube with podman driver; images loaded with `minikube image load`; `imagePullPolicy: IfNotPresent`.
- PostgreSQL 18 instead of CockroachDB.
- Single PostgreSQL replica; PVC `postgres-pvc` 5Gi.
- Database `tpkubernetes`, user `postgres`, generated 24-character password.
- ConfigMap values `APP_NAME=tp-kubernetes-backend` and `APP_VERSION=1.0.0`.
- Backend and frontend Deployments use `dnsConfig` option `ndots: 2`.
- ServiceAccount `backend` on backend Deployment only; frontend uses default ServiceAccount.
- SOPS with age instead of Sealed Secrets.
- Post-quantum hybrid age key at `~/.config/sops/age/keys.txt`; `.sops.yaml` rule for `manifests/.*\.env$`.
- Encrypted dotenv secret files `manifests/backend/backend-secret.env` and `manifests/database/postgres-secret.env`; no pre-commit hook.
- Secret deployment with `sops -d` piped to `kubectl create secret --from-env-file=/dev/stdin --dry-run=client -o yaml | kubectl apply -f -`.
- kube-prometheus-stack 96.14.1, release `prometheus`, chart default values.
- Default chart selectors kept; `release: prometheus` label added to ServiceMonitor `backend` and PrometheusRule `backend-alerts` in `todolist`.
- ServiceMonitor scrape interval 30s.
- Grafana dashboard provisioned from ConfigMap `grafana-dashboard-exam-backend` with label `grafana_dashboard: "1"` instead of manual import.
