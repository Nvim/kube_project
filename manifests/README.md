# Kubernetes manifests

Manifests for the todolist application (Phase 1). `kubectl` does not recurse
into sub-directories, so apply each directory explicitly.

```
manifests/
├── namespaces.yaml   # todolist, db
├── backend/          # Deployment, Service, ConfigMap, ServiceAccount, Role, RoleBinding
├── frontend/         # Deployment, Service, ConfigMap
└── database/         # PostgreSQL Deployment, Service, PVC
```

## Secrets

Secret values are **not** stored in Git: base64 in a `Secret` manifest is only
an encoding, not protection. The Secrets are created out-of-band from
git-ignored `.env` files (the `.env` rule of the repository `.gitignore`).
Only the `*.env.example` templates are committed. SOPS will be introduced
later to encrypt the values in Git.

```bash
cp manifests/backend/.env.example manifests/backend/.env
cp manifests/database/.env.example manifests/database/.env
# Edit both files and set the passwords.
# DB_USER / DB_PASSWORD (backend) must match POSTGRES_USER / POSTGRES_PASSWORD (database).
```

## Deployment order

```bash
# 1. Namespaces
kubectl apply -f manifests/namespaces.yaml

# 2. Secrets, out of band (idempotent: can be re-run to update a Secret)
kubectl create secret generic backend-secret -n todolist \
  --from-env-file=manifests/backend/.env --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic postgres-secret -n db \
  --from-env-file=manifests/database/.env --dry-run=client -o yaml | kubectl apply -f -

# 3. Application and database
kubectl apply -f manifests/backend -f manifests/frontend -f manifests/database
```

The `exam-kubernetes-backend:latest` and `exam-kubernetes-frontend:latest`
images are loaded into minikube with `minikube image load` (see the main
README), so their Deployments use `imagePullPolicy: IfNotPresent`.

## Database initialization

Once the `postgres` pod in the `db` namespace is running, create the `items`
table from the backend pod (it already has the `DB_*` variables):

```bash
kubectl cp resources/init_db.py <pod-backend>:/tmp/init_db.py -n todolist
kubectl exec -it <pod-backend> -n todolist -- python3 /tmp/init_db.py
```
