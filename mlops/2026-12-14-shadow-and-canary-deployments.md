# Shadow and Canary Deployments for ML Models

**Date:** 2026-12-14 · **Category:** MLOps

## What it is
Two ways to release a new model version without betting all traffic on it at once:

- **Shadow (dark) deployment**: the new model receives a **copy** of live requests
  and makes predictions, but users only ever see the old model's answer. You log
  both and compare.
- **Canary deployment**: a **small share** of real traffic (say 5%) is served by the
  new model. If metrics hold up, you increase the share step by step until it
  reaches 100%; if not, you roll back.

## Why it matters
Offline test scores do not guarantee production behaviour. Live data can differ
from the training set, latency can be worse, and feature pipelines can break in
ways a notebook never shows. These patterns catch problems while the impact is
zero (shadow) or small (canary).

## Key points
- **Shadow** = zero user risk, but no feedback on business outcomes (users never saw
  the new answers). Good first step, costs double the compute.
- **Canary** = real outcome metrics (clicks, conversions, complaints), small risk.
- Route canary traffic **stickily** (hash of user ID), so one user doesn't flip
  between models on every request.
- Decide promotion rules **before** the rollout: e.g. p95 latency < 200 ms,
  error rate not higher than the old model, agreement or business metric within X%.
- Shadow calls must never slow down or break the main response: run them async
  and swallow their errors.
- Keep the old model warm so rollback is a config change, not a redeploy.

## Example: a router that does both
```python
import hashlib
import random

def model_v1(x): return round(0.8 * x, 2)       # current production model
def model_v2(x): return round(0.82 * x, 2)      # candidate model

CANARY_PERCENT = 10
shadow_log = []

def bucket(user_id: str) -> int:
    """Stable 0-99 bucket per user, so routing is sticky."""
    return int(hashlib.sha256(user_id.encode()).hexdigest(), 16) % 100

def predict(user_id: str, x: float, mode: str = "canary"):
    if mode == "shadow":
        live = model_v1(x)
        try:
            shadow_log.append({"user": user_id, "v1": live, "v2": model_v2(x)})
        except Exception:
            pass                                  # shadow must never break the request
        return live, "v1"
    if bucket(user_id) < CANARY_PERCENT:
        return model_v2(x), "v2"
    return model_v1(x), "v1"

random.seed(0)
users = [f"user-{i}" for i in range(1000)]
served = [predict(u, random.uniform(10, 100))[1] for u in users]
print("share on v2:", served.count("v2") / len(served))       # roughly 0.10
print("sticky:", predict("user-7", 50)[1] == predict("user-7", 50)[1])  # True

for u in users[:3]:
    predict(u, 50.0, mode="shadow")
print(shadow_log[0])        # {'user': 'user-0', 'v1': 40.0, 'v2': 41.0}
```
In a real system the same idea lives in a service mesh or serving tool
(weighted routes / traffic splitting), and `shadow_log` becomes a table you
analyse for disagreement, latency and errors.

## Takeaway
Shadow first to check the new model works on real inputs with no risk, then canary
to check it actually improves outcomes, with promotion and rollback rules written
down in advance.

## Practice questions
1. A new fraud model scores higher offline. Why might you run it in shadow mode first instead of going straight to a 5% canary?
2. During a canary, users see the new model on some requests and the old one on others, and complaints rise. What routing mistake probably caused this?
3. Shadow mode shows the new model disagrees with the old one on 12% of requests. Is that good or bad?
4. Why should the promotion and rollback rules be written down before the canary starts?

<details>
<summary>Answers</summary>

1. Shadow mode tests the model on real production inputs (feature pipeline, latency, errors, odd values) with **zero user impact**. A fraud model that wrongly blocks payments hurts real customers even at 5%.
2. Routing was **not sticky**, e.g. random per request instead of a hash of the user ID, so one user flipped between models and got inconsistent results.
3. On its own it is **neither**. It tells you where to look: sample the disagreements and check which model was right once labels arrive. Disagreement is expected if the new model is better; it just needs to be explained.
4. So the decision is not made after looking at noisy early numbers and wanting the launch to succeed. Fixed thresholds (latency, error rate, business metric) make rollback automatic and unbiased.
</details>
