# Kubernetes Rolling Updates and Rollbacks

**Date:** 2026-12-23 · **Category:** DevOps

## What it is
When you change a Deployment's pod template (usually a new image tag), Kubernetes
performs a **rolling update**: it creates a new ReplicaSet and gradually shifts pods from
the old version to the new one, so the app keeps serving traffic the whole time. Because
old ReplicaSets are kept, you can **roll back** to a previous revision with one command.

## Why it matters
Zero-downtime deploys are the baseline expectation for web services. Knowing the knobs
lets you trade speed against safety, and knowing the rollback commands turns a bad deploy
from an outage into a short blip.

## How it works
- `strategy.type: RollingUpdate` is the default (the alternative, `Recreate`, kills all
  old pods first, which causes downtime but avoids two versions running at once).
- **`maxSurge`**: how many pods *above* the desired count may exist during the rollout.
- **`maxUnavailable`**: how many pods *below* the desired count are allowed.
  Both accept a number or a percentage; the default for each is 25%.
  `maxSurge: 1, maxUnavailable: 0` = never drop capacity, add one new pod at a time.
- A new pod only counts as available once its **readiness probe** passes (and it has
  stayed ready for `minReadySeconds`, if set). Without a readiness probe, Kubernetes may
  send traffic to pods that haven't finished starting.
- `progressDeadlineSeconds` (default 600) marks the rollout as failed if it stops making
  progress, e.g. the new image crash-loops. Kubernetes does **not** roll back
  automatically; your pipeline or you must do that.
- `revisionHistoryLimit` (default 10) controls how many old ReplicaSets are kept for rollbacks.
- During the rollout both versions serve traffic, so database migrations and API changes
  must be backward compatible (expand first, contract later).

## Example
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 4
  revisionHistoryLimit: 5
  minReadySeconds: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels: { app: web }
  template:
    metadata:
      labels: { app: web }
    spec:
      containers:
        - name: web
          image: ghcr.io/example/web:1.4.0
          ports: [{ containerPort: 8080 }]
          readinessProbe:
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 5
```
Deploy, watch, and roll back:
```bash
kubectl set image deployment/web web=ghcr.io/example/web:1.5.0
kubectl annotate deployment/web kubernetes.io/change-cause="release 1.5.0"  # shows in history
kubectl rollout status deployment/web --timeout=5m   # non-zero exit if it fails -> use in CI
kubectl rollout history deployment/web
kubectl rollout undo deployment/web                   # back to previous revision
kubectl rollout undo deployment/web --to-revision=3   # or a specific one
kubectl rollout pause deployment/web                  # batch several edits, then:
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web                # re-create pods with same spec
```
A simple CI pattern: `kubectl rollout status ... || kubectl rollout undo deployment/web`.

## Takeaway
Rolling updates are only as safe as your readiness probes. Set `maxSurge`/`maxUnavailable`
deliberately, gate CI on `kubectl rollout status`, and keep `kubectl rollout undo` as
your first move when a deploy goes wrong.
