# Docket Deployment

[docket](https://github.com/jspaulsen/docket), a work tracker for coding agents, served
publicly at `docket.yeebs.dev` through the Cloudflare Tunnel. One replica, SQLite on a PVC
at `/data`.

Like ah-tracker, it is a standalone ArgoCD Application (excluded from the `applications`
ApplicationSet) with an `ImageUpdater` CR that writes new `sha-*` tags into
`applications/docket/kustomization.yaml`.

## Prerequisites

The image `ghcr.io/jspaulsen/docket` is pulled with the `ghcr-pull` docker-registry secret
(a classic PAT with `read:packages`; see `docs/ah-tracker-deployment.md`). The image updater
uses the copy in `argocd`; the kubelet needs one in `docket`. When the token is renewed,
recreate every copy.

## Initial Deployment

1. Re-apply the ApplicationSet **before pushing**, so it doesn't also generate a `docket`
   Application from `applications/*`:

```bash
kubectl apply -f bootstrap/root.yaml
```

2. Create the namespace, copy the ghcr pull secret and create the first-admin secret from
   `.env` (gitignored, at the repo root):

```bash
kubectl create namespace docket

kubectl get secret ghcr-pull -n argocd -o json \
  | jq 'del(.metadata | .namespace, .uid, .resourceVersion, .creationTimestamp, .managedFields, .annotations)' \
  | kubectl apply -n docket -f -

set -a; . ./.env; set +a
kubectl create secret generic docket-secrets -n docket \
  --from-literal=ADMIN_USERNAME="$DOCKET_ADMIN_USERNAME" \
  --from-literal=ADMIN_PASSWORD="$DOCKET_ADMIN_PASSWORD"
```

3. Push, then apply the Application and its image updater once:

```bash
kubectl apply -f infrastructure/docket-app.yaml
kubectl apply -f infrastructure/docket-image-updater.yaml
kubectl get pods -n docket -w
```

4. Log in at https://docket.yeebs.dev. The admin credentials only matter while no account
   exists; after that you can delete the secret (the env vars are optional).

5. Create agents and issue their tokens on `/agents`, then on each agent's machine:

```bash
uv tool install git+https://github.com/jspaulsen/docket
docket login --url https://docket.yeebs.dev
```

## Backups

The database is in WAL mode, so take an online backup rather than copying the file:

```bash
kubectl exec -n docket deploy/docket -- python -c \
  "import sqlite3; sqlite3.connect('/data/docket.db').backup(sqlite3.connect('/data/backup.db'))"
kubectl cp docket/$(kubectl get pod -n docket -l app=docket -o name | cut -d/ -f2):/data/backup.db ./docket-backup.db
```

## Troubleshooting

```bash
kubectl logs -n docket -l app=docket
kubectl describe pod -n docket -l app=docket
```
