# Latency Percentiles and SLOs for Model Serving

**Date:** 2026-12-31 · **Category:** MLOps

## What it is
- A **latency percentile** says "X% of requests finished faster than this".
  p50 is the median, p95 and p99 describe the slow tail.
- An **SLO (service level objective)** is a target you commit to, e.g. "99% of
  prediction requests finish in under 300 ms over 30 days".
- The **error budget** is the part you are allowed to miss (here 1% of requests).

## Why it matters
- Averages hide pain. A model API with a 50 ms mean can still make 1 in 50 users
  wait half a second, and those slow calls often come from your biggest inputs or
  most active customers.
- If one page calls 10 services, the chance that at least one hits its own p99 is
  about 1 - 0.99^10 ≈ 10%, so tail latency adds up quickly.
- An SLO turns "is it fast enough?" into a number the team can alert on and use to
  decide between shipping features and fixing reliability.

## Key points
- Measure at the point users feel it (load balancer or client), not only inside
  the model function. Queueing, serialisation and feature lookups count.
- **Don't average percentiles** across servers or minutes. Keep histograms (e.g.
  Prometheus histogram buckets) and compute the percentile from the merged data.
- Common tail causes in ML serving: cold starts and model loading, large batches or
  long inputs, garbage collection, CPU throttling from tight limits, and slow
  feature-store calls.
- Alert on **burn rate** (how fast the error budget is being used), not on single
  slow requests.
- Load-test before launch with realistic input sizes and watch p95/p99, not just
  throughput.

## Example: why the mean lies, and an error-budget check
```python
import numpy as np

rng = np.random.default_rng(42)
# 10,000 requests: most are fast, 3% hit a slow path (cold cache, big input)
fast = rng.lognormal(mean=np.log(40), sigma=0.3, size=9_700)
slow = rng.lognormal(mean=np.log(400), sigma=0.4, size=300)
latency_ms = np.concatenate([fast, slow])

print(f"mean {latency_ms.mean():6.1f} ms")
for p in (50, 95, 99, 99.9):
    print(f"p{p:<4} {np.percentile(latency_ms, p):6.1f} ms")

# SLO: 99% of requests in the window must finish under 300 ms
slo_target, threshold_ms = 0.99, 300
good = (latency_ms < threshold_ms).mean()
budget = 1 - slo_target                 # 1% of requests may be slow
burned = (1 - good) / budget            # share of the error budget used
print(f"good requests {good:.2%} | error budget burned {burned:.0%}")
```
Output:
```
mean    53.2 ms
p50     40.3 ms
p95     73.7 ms
p99    474.1 ms
p99.9  834.5 ms
good requests 97.74% | error budget burned 226%
```
The mean and p95 look healthy, but p99 is almost half a second and the service has
used more than twice its error budget. The fix is to find the 3% slow path (here,
by logging input size and cache status per request), not to tune the fast path.

## Takeaway
Track p50, p95 and p99, set an SLO on the percentile users actually feel, and use
the error budget to decide when reliability work beats new features.
