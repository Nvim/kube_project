# Kubernetes manifests

`kubectl` does not recurse into subdirectories, so apply each directory explicitly.

## Deploy

Install the tools with `mise install`. Put the age private key at `~/.config/sops/age/keys.txt` so SOPS can decrypt the secrets.

Build the images with Podman and load them into Minikube (subject phase 0).

Create the namespaces and secrets, then apply the application manifests.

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
helm repo update
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace --version 96.14.1 --wait
kubectl apply -f manifests/monitoring
```

Grafana loads the dashboard from `manifests/monitoring/grafana-dashboard.yaml`. Run each port-forward in a separate terminal and read the Grafana admin password.

```bash
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
```

```bash
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090
```

```bash
kubectl get secret prometheus-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
```

## Initialize the database

Wait for PostgreSQL and the backend to be ready, then run the initialization script in the backend pod.

```bash
kubectl rollout status deployment/postgres -n db
kubectl rollout status deployment/backend -n todolist
BACKEND_POD=$(kubectl get pod -n todolist -l app=backend -o jsonpath='{.items[0].metadata.name}')
kubectl cp resources/init_db.py "$BACKEND_POD":/tmp/init_db.py -n todolist
kubectl exec -it "$BACKEND_POD" -n todolist -- python3 /tmp/init_db.py
```

## Vault

Install Vault in dev mode.

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update
helm install vault hashicorp/vault --namespace vault --create-namespace \
  --version 0.35.0 --set server.dev.enabled=true --wait
```

Port-forward Vault in a separate terminal.

```bash
kubectl port-forward -n vault svc/vault 8200
```

Log in to Vault.

```bash
export VAULT_ADDR=http://127.0.0.1:8200
vault login root
```

Enable the database secrets engine and configure the PostgreSQL connection with the existing credentials. Automatic rotation is disabled.

```bash
vault secrets enable database
DB_PASSWORD=$(kubectl get secret postgres-secret -n db -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d)
vault write database/config/postgresql \
  plugin_name=postgresql-database-plugin \
  allowed_roles=ro \
  connection_url="postgresql://{{username}}:{{password}}@postgres.db.svc.cluster.local:5432/tpkubernetes" \
  username=postgres \
  password="$DB_PASSWORD" \
  disable_automated_rotation=true
```

Create the `ro` role.

```bash
creation=$(cat <<'SQL'
CREATE ROLE "{{name}}" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';
GRANT CONNECT ON DATABASE tpkubernetes TO "{{name}}";
GRANT USAGE ON SCHEMA public TO "{{name}}";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "{{name}}";
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO "{{name}}";
SQL
)
revocation=$(cat <<'SQL'
REVOKE ALL PRIVILEGES ON ALL TABLES IN SCHEMA public FROM "{{name}}";
REVOKE USAGE ON SCHEMA public FROM "{{name}}";
REVOKE CONNECT ON DATABASE tpkubernetes FROM "{{name}}";
DROP ROLE IF EXISTS "{{name}}";
SQL
)
vault write database/roles/ro \
  db_name=postgresql \
  default_ttl=1h max_ttl=24h \
  creation_statements="$creation" \
  revocation_statements="$revocation" \
  rollback_statements='DROP ROLE IF EXISTS "{{name}}";'
```

Enable Kubernetes authentication for the backend ServiceAccount.

```bash
vault auth enable kubernetes
kubectl exec -n vault vault-0 -- cat /var/run/secrets/kubernetes.io/serviceaccount/ca.crt > /tmp/vault-ca.crt
vault write auth/kubernetes/config \
  kubernetes_host=https://kubernetes.default.svc:443 \
  kubernetes_ca_cert=@/tmp/vault-ca.crt
vault policy write ro - <<'EOF'
path "database/creds/ro" {
  capabilities = ["read"]
}
EOF
vault write auth/kubernetes/role/backend \
  bound_service_account_names=backend \
  bound_service_account_namespaces=todolist \
  token_policies=ro \
  token_ttl=1h token_max_ttl=24h
```

Test the login with the backend ServiceAccount.

```bash
TOKEN=$(kubectl create token backend -n todolist)
vault write auth/kubernetes/login role=backend jwt="$TOKEN"
```

Vault dev mode stores configuration in memory. Rerun these commands after the `vault-0` pod restarts.

## Ingress

Install cert-manager and enable the minikube ingress addon.

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager --namespace cert-manager \
  --create-namespace --version 1.22.0 --set crds.enabled=true --wait

minikube addons enable ingress
kubectl patch configmap ingress-nginx-controller -n ingress-nginx \
  --type merge -p '{"data":{"worker-processes":"1"}}'
kubectl rollout restart deployment ingress-nginx-controller -n ingress-nginx
kubectl rollout status deployment ingress-nginx-controller -n ingress-nginx
kubectl patch svc ingress-nginx-controller -n ingress-nginx \
  --type merge -p '{"spec":{"type":"LoadBalancer"}}'
```

Apply the Issuer, Certificate and Ingress.

```bash
kubectl apply -f manifests/ingress
kubectl wait -n todolist --for=condition=Ready certificate/app-localhost-tls --timeout=120s
```

Run the tunnel in a separate terminal and map `app.localhost` to the minikube IP.

```bash
sudo env PATH="$PATH" HOME="$HOME" minikube tunnel
echo "$(minikube ip) app.localhost" | sudo tee -a /etc/hosts
```

Browsers resolve `.localhost` names to loopback and ignore `/etc/hosts`. Forward loopback ports 80 and 443 to the ingress controller in another terminal.

```bash
sudo env PATH="$PATH" HOME="$HOME" kubectl port-forward -n ingress-nginx \
  --address 127.0.0.1 svc/ingress-nginx-controller 443:443 80:80
```

Open `https://app.localhost`. `/` routes to the frontend and `/api` routes to the backend.

## Logging

Add the OpenSearch and Fluent Bit Helm repositories.

```bash
helm repo add opensearch https://opensearch-project.github.io/helm-charts/
helm repo add fluent https://fluent.github.io/helm-charts/
helm repo update
```

Install OpenSearch and OpenSearch Dashboards in namespace `logging`. Single-node mode is enabled because the OpenSearch bootstrap check requires `vm.max_map_count` to be at least `262144` and minikube has `65530`.

```bash
helm install opensearch opensearch/opensearch --namespace logging --create-namespace \
  -f resources/values-opensearch.yaml --version 3.11.0 --set singleNode=true
helm install opensearch-dashboards opensearch/opensearch-dashboards --namespace logging \
  -f resources/values-opensearch-dashboards.yaml --version 3.10.0
```

Create the custom parsers ConfigMap and install Fluent Bit.

```bash
kubectl apply -f manifests/logging/fluent-bit-custom-parsers.yaml
helm install fluent-bit fluent/fluent-bit --namespace logging \
  -f manifests/logging/values-fluentbit.yaml --version 0.59.1
```

Wait for OpenSearch, OpenSearch Dashboards and Fluent Bit to be ready. OpenSearch takes a few minutes and installs two plugins on every start.

```bash
kubectl wait -n logging --for=condition=Ready pod/opensearch-cluster-master-0 --timeout=10m
kubectl rollout status deployment/opensearch-dashboards -n logging --timeout=5m
kubectl rollout status daemonset/fluent-bit -n logging --timeout=5m
kubectl get pods -n logging
```

Port-forward OpenSearch Dashboards.

```bash
kubectl -n logging port-forward svc/opensearch-dashboards 5601:5601
```

Open `http://localhost:5601`, go to "Dashboards Management", then "Index patterns", and create the index pattern `todolist*` with time field `@timestamp`. In "Discover", filter logs with `kubernetes.namespace_name: todolist` and `kubernetes.pod_name: backend-*` or `kubernetes.pod_name: frontend-*`.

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
- Vault chart 0.35.0, release `vault` in namespace `vault`, dev mode, chart default values.
- Vault database connection `postgresql`; role `ro` default TTL 1h and max TTL 24h.
- Vault Kubernetes auth role `backend` bound to ServiceAccount `backend` in `todolist`; policy `ro` reads `database/creds/ro`; token TTL 1h and max TTL 24h.
- Vault CLI installed with mise.
- cert-manager chart 1.22.0 with CRDs and chart default values.
- Ingress controller from `minikube addons enable ingress`, `worker-processes: "1"`, Service type LoadBalancer with minikube tunnel.
- Issuer `selfsigned-issuer` in `todolist`; Certificate `app-localhost-tls`; Ingress `app-ingress`.
- `app.localhost` mapped to the minikube IP in `/etc/hosts`, with loopback ports 80 and 443 forwarded to the ingress controller for browsers.
- Self-signed Issuer only; Vault PKI bonus not used.
- OpenSearch chart 3.11.0, release `opensearch`, `resources/values-opensearch.yaml` with `singleNode=true` to skip the bootstrap check.
- OpenSearch Dashboards chart 3.10.0, release `opensearch-dashboards`, `resources/values-opensearch-dashboards.yaml`.
- Fluent Bit chart 0.59.1, release `fluent-bit`, DaemonSet, values in `manifests/logging/values-fluentbit.yaml`.
- Custom parsers ConfigMap `fluent-bit-custom-parsers`; CRI log decoding enabled in the tail input; `uvicorn_access` regex adjusted for the actual backend log format.
- Index pattern `todolist*` with time field `@timestamp`.
