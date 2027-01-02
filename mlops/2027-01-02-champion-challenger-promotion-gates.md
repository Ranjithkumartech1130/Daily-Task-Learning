# Champion vs. Challenger: Automated Model Promotion Gates

**Date:** 2027-01-02 · **Category:** MLOps

## What it is
The **champion** is the model currently serving production traffic. A
**challenger** is a newly trained candidate. A **promotion gate** is an automated
check in the training pipeline that decides whether the challenger is good
enough to replace the champion, before any human clicks "deploy".

## Why it matters
- Retraining on a schedule is easy; knowing the new model is actually better is not.
- A challenger can look better by luck on a small test set, or win on accuracy
  while getting slower, bigger or unfair to one user segment.
- A clear, coded rule stops "it looked fine in my notebook" promotions and gives
  an audit trail of why each model was (or wasn't) shipped.

## Key points
- **Same data for both:** score champion and challenger on the *same* frozen
  holdout set (ideally recent data), so the comparison is paired.
- **Account for noise:** a 0.5-point gain on 500 rows may be chance. Use a
  **paired bootstrap** (resample rows, compute the difference each time) and
  require the lower bound of the confidence interval to clear your minimum gain.
- **Guardrail metrics:** the challenger must not break latency, model size,
  calibration or per-segment metrics (e.g. new vs. returning users, regions).
- **Fail closed:** if any check errors or data is missing, keep the champion.
- **Offline gate first, then online:** passing the gate earns a shadow or canary
  rollout, not an instant 100% switch.
- **Log everything:** metrics, CI, model versions and the decision go into the
  model registry so you can explain the choice later.

## Example: paired bootstrap gate
```python
import random

random.seed(7)

# 1 = correct prediction, 0 = wrong, on the SAME 500 holdout rows
n = 500
champion = [1 if random.random() < 0.82 else 0 for _ in range(n)]
# challenger fixes some of the champion's mistakes but adds a few new ones
challenger = [
    (1 if random.random() < 0.30 else 0) if c == 0 else (0 if random.random() < 0.03 else 1)
    for c in champion
]

def accuracy(xs):
    return sum(xs) / len(xs)

def paired_bootstrap(a, b, rounds=2000):
    """Resample row indices; both models are scored on the same rows each time."""
    diffs = []
    idx = range(len(a))
    for _ in range(rounds):
        sample = random.choices(idx, k=len(a))
        diffs.append(sum(b[i] - a[i] for i in sample) / len(sample))
    diffs.sort()
    return diffs[int(0.025 * rounds)], diffs[int(0.975 * rounds)]

def promotion_gate(a, b, min_gain=0.0, latency_ok=True):
    lo, hi = paired_bootstrap(a, b)
    checks = {
        "lower CI bound above min gain": lo > min_gain,
        "latency budget met": latency_ok,
    }
    return all(checks.values()), (lo, hi), checks

print(f"champion accuracy:   {accuracy(champion):.3f}")
print(f"challenger accuracy: {accuracy(challenger):.3f}")
ok, (lo, hi), checks = promotion_gate(champion, challenger)
print(f"95% CI for gain: [{lo:+.3f}, {hi:+.3f}]")
for name, passed in checks.items():
    print(f"  {'PASS' if passed else 'FAIL'}  {name}")
print("promote" if ok else "keep champion")
```
Output:
```
champion accuracy:   0.830
challenger accuracy: 0.838
95% CI for gain: [-0.016, +0.032]
  FAIL  lower CI bound above min gain
  PASS  latency budget met
keep champion
```
The challenger is 0.8 points better, but the interval includes zero, so the gate
keeps the champion. With `random.seed(1)` the gain is +3.4 points with a CI of
about [+0.012, +0.058], and the gate says `promote`.

## Takeaway
Compare models on the same recent holdout, require the gain to survive a
confidence interval, check guardrails, and fail closed. Passing the gate only
earns a canary, not a full rollout.
