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
