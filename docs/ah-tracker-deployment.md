# AH Tracker Deployment

[wow-forever-ah-tracker](https://github.com/jspaulsen/wow-forever-ah-tracker), served
publicly at `ah.yeebs.dev` through the Cloudflare Tunnel. One replica, SQLite on a PVC at
`/data`.

Like herald, it is a standalone ArgoCD Application (excluded from the `applications`
ApplicationSet) with an `ImageUpdater` CR that writes new `sha-*` tags into
`applications/ah-tracker/kustomization.yaml`.

## Prerequisites

The image `ghcr.io/jspaulsen/wow-forever-ah-tracker` is private. Pulling it needs a
**classic** personal access token with only the `read:packages` scope (ghcr does not accept
fine-grained tokens). The same token is stored twice as a `ghcr-pull` docker-registry
secret: in `ah-tracker` for the kubelet, and in `argocd` for the image updater. When the
token expires, renew it and recreate both secrets.

## Initial Deployment

1. Re-apply the ApplicationSet **before pushing**, so it doesn't also generate an
   `ah-tracker` Application from `applications/*`:

```bash
kubectl apply -f bootstrap/root.yaml
```

2. Create the namespace, the ghcr pull secrets and the first-admin secret:

```bash
kubectl create namespace ah-tracker

read -rsp 'ghcr token: ' GHCR_TOKEN; echo
for ns in ah-tracker argocd; do
  kubectl create secret docker-registry ghcr-pull -n "$ns" \
    --docker-server=ghcr.io --docker-username=jspaulsen --docker-password="$GHCR_TOKEN"
done
unset GHCR_TOKEN

kubectl create secret generic ah-tracker-secrets -n ah-tracker \
  --from-literal=ADMIN_USERNAME=admin \
  --from-literal=ADMIN_PASSWORD='change-me'
```

3. Push, then apply the Application and its image updater once:

```bash
kubectl apply -f infrastructure/ah-tracker-app.yaml
kubectl apply -f infrastructure/ah-tracker-image-updater.yaml
kubectl get pods -n ah-tracker -w
```

4. Log in at https://ah.yeebs.dev and create the other users on `/admin`. The admin
   credentials are only used while no users exist; you can delete the secret afterwards
   (the env vars are optional).

## One-off Commands

```bash
kubectl exec -n ah-tracker deploy/ah-tracker -- python -m ah_tracker seed-watchlist --username <name>
kubectl exec -n ah-tracker deploy/ah-tracker -- python -m ah_tracker backfill-history
```

## Backups

The database is in WAL mode; take an online backup rather than copying the file:

```bash
kubectl exec -n ah-tracker deploy/ah-tracker -- python -c \
  "import sqlite3; sqlite3.connect('/data/ah_tracker.db').backup(sqlite3.connect('/data/backup.db'))"
kubectl cp ah-tracker/$(kubectl get pod -n ah-tracker -l app=ah-tracker -o name | cut -d/ -f2):/data/backup.db ./ah_tracker-backup.db
```

## Troubleshooting

```bash
kubectl logs -n ah-tracker -l app=ah-tracker
kubectl describe pod -n ah-tracker -l app=ah-tracker
```
