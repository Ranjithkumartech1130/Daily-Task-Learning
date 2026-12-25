# Kubernetes ConfigMaps and Secrets

**Date:** 2026-12-25 · **Category:** DevOps

## What it is
A **ConfigMap** is a Kubernetes object that holds non-sensitive configuration as key/value
pairs (log level, feature flags, a whole `nginx.conf`). A **Secret** has the same shape but
is meant for sensitive values (database passwords, API tokens, TLS keys). Both let you keep
configuration *out of the container image*, so the same image runs in dev, staging and prod.

## Why it matters
- **One image, many environments:** only the ConfigMap/Secret changes between clusters.
- **No credentials baked into images** or committed next to the Dockerfile.
- A common interview and on-call topic: "I updated the ConfigMap, why didn't my app
  notice?" has a precise answer (see below).

## Key points
- **Two ways to consume them:**
  - as **environment variables** (`env` / `envFrom`): read once, when the container
    starts. Editing the ConfigMap later does **not** change a running process's env.
  - as **files in a volume**: each key becomes a file. The kubelet refreshes mounted files
    after an update (with a delay of up to a minute or so), but your app still has to
    re-read the file. Files mounted with `subPath` are **never** refreshed.
- To roll out a config change reliably, restart the pods:
  `kubectl rollout restart deployment/<name>`, or put a hash of the config in a pod
  annotation so any change triggers a new rollout (a common Helm pattern).
- **Secrets are base64-encoded, not encrypted.** Anyone who can `get` the Secret can
  decode it. Protect them with RBAC, enable encryption at rest for etcd, and consider an
  external manager (Vault, a cloud secrets manager, External Secrets Operator).
- Use `stringData` when writing Secret manifests by hand: you give plain text and the API
  server encodes it for you.
- Size limit: a ConfigMap's data can't exceed 1 MiB; larger files belong in a volume or
  object storage.
- Mark config as `immutable: true` when it should never change in place; it prevents
  accidental edits and reduces load on the API server.

## Example
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  LOG_LEVEL: "info"
  FEATURE_NEW_CHECKOUT: "false"
---
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
type: Opaque
stringData:
  DATABASE_URL: "postgres://app:change-me@db:5432/shop"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: myorg/api:1.4.0
          envFrom:
            - configMapRef: { name: api-config }   # all keys become env vars
            - secretRef: { name: api-secrets }
```
Useful commands:
```bash
kubectl create configmap api-config --from-literal=LOG_LEVEL=debug --dry-run=client -o yaml
kubectl create secret generic api-secrets --from-literal=DATABASE_URL='postgres://...'
kubectl get secret api-secrets -o jsonpath='{.data.DATABASE_URL}' | base64 -d   # shows why base64 isn't security
kubectl rollout restart deployment/api                                          # pick up env changes
```

## Takeaway
ConfigMaps and Secrets separate config from code. Env vars are fixed at container start,
mounted files refresh (except `subPath`), and Secrets are only encoded, so lock them down
with RBAC and encryption at rest.
