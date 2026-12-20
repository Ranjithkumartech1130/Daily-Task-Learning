# Kubernetes Resource Requests and Limits

**Date:** 2026-12-20 · **Category:** DevOps

## What it is
Every container in a Pod can declare how much CPU and memory it needs:
- **requests**: the amount Kubernetes *reserves* for the container. The scheduler only
  places a Pod on a node that still has this much unreserved capacity.
- **limits**: the *maximum* the container is allowed to use at runtime.

## Why it matters
Without requests, the scheduler packs Pods blindly and nodes get overloaded. Without
limits, one leaking container can starve its neighbours. Wrong values show up as
`OOMKilled` restarts, slow APIs (CPU throttling) or a cluster that costs far more than it
needs to. Getting these right is one of the most practical day-one Kubernetes skills.

## Key points
- **Units:** CPU is in cores, `1` = one core, `250m` = a quarter core (m = millicores).
  Memory uses bytes with suffixes: `128Mi`, `1Gi` (binary) or `128M` (decimal).
- **Scheduling uses requests, not real usage.** A node with 4 CPUs can fit eight Pods that
  each request `500m`, even if they are all idle.
- **CPU is compressible:** going over the CPU limit means the container gets *throttled*
  (slowed down), not killed.
- **Memory is not compressible:** going over the memory limit gets the container
  *OOMKilled* and restarted. Check with `kubectl describe pod` (look for
  `Last State: Terminated, Reason: OOMKilled`).
- **QoS classes** decide who is evicted first when a node runs short of memory:
  - *Guaranteed*: every container has requests = limits for both CPU and memory.
  - *Burstable*: at least one request or limit set, but not Guaranteed.
  - *BestEffort*: nothing set. Evicted first.
- If you set only a limit, Kubernetes copies it into the request too.
- A common pattern: set memory request = memory limit (predictable), set a CPU request but
  be careful with tight CPU limits on latency-sensitive services, since throttling hurts
  response times.
- Measure before tuning: `kubectl top pod` (needs metrics-server) shows actual usage.

## Example
```yaml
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
          image: nginx:1.27
          resources:
            requests:
              cpu: "250m"        # reserve a quarter core for scheduling
              memory: "256Mi"
            limits:
              cpu: "500m"        # throttled above half a core
              memory: "256Mi"    # OOMKilled above 256Mi
```
Useful commands:
```bash
kubectl apply -f api.yaml
kubectl get pod -l app=api -o jsonpath='{.items[0].status.qosClass}'   # Burstable
kubectl top pod -l app=api                                              # real usage
kubectl describe node <node-name> | grep -A 8 "Allocated resources"     # reserved vs capacity
```
Here the QoS class is *Burstable* because the CPU request (250m) differs from the CPU
limit (500m). Setting both CPU values to `500m` would make it *Guaranteed*.

## Takeaway
Requests are for the scheduler, limits are for runtime. Set memory carefully because going
over means a kill, treat CPU limits as a throttle, and base your numbers on measured usage
rather than guesses.
