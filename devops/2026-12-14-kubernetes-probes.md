# Kubernetes Liveness, Readiness and Startup Probes

**Date:** 2026-12-14 · **Category:** DevOps

## What it is
Probes are health checks the kubelet runs against each container in a Pod:

- **Liveness probe**: "Is this process stuck?" If it keeps failing, Kubernetes
  **restarts the container**.
- **Readiness probe**: "Can this container take traffic right now?" If it fails,
  the Pod is **removed from the Service endpoints** (no restart).
- **Startup probe**: "Has the app finished booting?" Liveness and readiness checks
  are held back until it succeeds, which protects slow-starting apps.

## Why it matters
Without probes, Kubernetes only knows whether the process is running. A deadlocked
app, or one still warming its cache, keeps receiving requests and users see errors.
Good probes give you self-healing and zero-downtime rolling updates.

## Key points
- Check types: `httpGet` (2xx/3xx = success), `tcpSocket`, `exec` (exit code 0) and `grpc`.
- Main knobs: `initialDelaySeconds`, `periodSeconds`, `timeoutSeconds`,
  `failureThreshold`. Worst-case time before action ≈ `periodSeconds × failureThreshold`.
- **Liveness should be cheap and local.** Do not check the database in a liveness
  probe: if the DB goes down, every Pod restarts in a loop and makes things worse.
- **Readiness can check dependencies**, because failing only stops traffic.
- Use a startup probe instead of a huge `initialDelaySeconds` on liveness.
- During a rolling update, new Pods only get traffic once readiness passes.

## Example: a Deployment with all three probes
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
spec:
  replicas: 3
  selector:
    matchLabels: { app: web-api }
  template:
    metadata:
      labels: { app: web-api }
    spec:
      containers:
        - name: api
          image: myrepo/web-api:1.4.2
          ports:
            - containerPort: 8080
          startupProbe:            # up to 30 x 5s = 150s to boot
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 5
            failureThreshold: 30
          livenessProbe:           # process alive and not deadlocked
            httpGet: { path: /healthz, port: 8080 }
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:          # dependencies ok, ready for traffic
            httpGet: { path: /ready, port: 8080 }
            periodSeconds: 5
            failureThreshold: 2
```
Useful commands while debugging:
```bash
kubectl describe pod <pod-name>      # "Liveness probe failed" events show up here
kubectl get endpoints web-api        # Pods failing readiness are missing from this list
kubectl get pods -w                  # watch RESTARTS climb if liveness keeps failing
```

## Takeaway
Liveness = restart me, readiness = don't send me traffic, startup = give me time to
boot. Keep liveness simple, put dependency checks in readiness, and use a startup
probe for slow apps.

## Common mistakes
- **Same endpoint for liveness and readiness.** If `/healthz` also checks the database,
  a short DB outage fails liveness on every Pod and Kubernetes restarts them all at
  once. Keep liveness local and put dependency checks behind a separate readiness path.
- **Timeouts that are too tight.** The default `timeoutSeconds` is 1 second. Under heavy
  load (or a garbage-collection pause) a healthy app can miss it, fail liveness and get
  restarted right when it is busiest. Measure real response times and leave headroom.
- **Using a big `initialDelaySeconds` instead of a startup probe.** A fixed delay is
  either too short on a slow node (restart loop) or wastes time on a fast one. A startup
  probe waits exactly as long as the app needs, up to the limit you set.
- **Expensive health checks.** A probe that runs a heavy SQL query every 5 seconds on
  every replica adds real load. Health endpoints should be cheap and return quickly.
- **No probes at all on the readiness side.** Without readiness, rolling updates send
  traffic to Pods that are still loading, and users see errors during every deploy.
