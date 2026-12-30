# When to Retrain a Model: Scheduled, Drift and Performance Triggers

**Date:** 2026-12-30 · **Category:** MLOps

## What it is
A **retraining trigger** is the rule that decides when a production model gets
retrained on fresh data. There are three common kinds:

- **Scheduled**: retrain every N days or weeks, whatever happens.
- **Drift-based**: retrain when the input data distribution moves too far from the
  training data (e.g. PSI above a threshold).
- **Performance-based**: retrain when measured quality on labelled live data drops
  below the release baseline.

Most real systems combine them, with guard rails so retraining doesn't fire too often.

## Why it matters
- Models decay: prices change, user behaviour shifts, new products appear.
- Retraining too rarely loses money quietly; retraining on every wobble wastes compute
  and can ship a worse model trained on a weird week.
- A written rule makes retraining predictable, testable and easy to explain.

## Key points
- **Performance beats drift when labels exist.** Drift says "inputs changed", not
  "predictions got worse". Some drift is harmless.
- **Drift is the early warning** when labels arrive late (loan defaults, churn).
- **Keep a schedule as a safety net**, so a model never gets very old just because
  monitoring missed something.
- **Guard rails**:
  - *Minimum new data*: don't retrain on a few hundred rows.
  - *Cooldown*: no retraining again within a few days of the last run.
  - *Promotion gate*: the new model must beat the current one on a recent hold-out
    set before it replaces it. Retraining is not the same as deploying.
- Log **why** each retrain happened; it helps when someone asks why the model changed.
- If drift keeps firing, the fix may be new features or a new model, not more retraining.

## Example: a retraining decision function
```python
from dataclasses import dataclass
from datetime import date

@dataclass
class Status:
    today: date
    last_trained: date
    psi_max: float              # worst feature drift (PSI) this week
    live_auc: float | None      # None if labels haven't arrived yet
    baseline_auc: float         # AUC on the test set at release
    new_labelled_rows: int

def should_retrain(s: Status, max_age_days=30, psi_limit=0.25,
                   max_auc_drop=0.03, min_rows=5_000, cooldown_days=3):
    age = (s.today - s.last_trained).days
    if age < cooldown_days:
        return False, f"cooldown: trained {age} day(s) ago"
    if s.new_labelled_rows < min_rows:
        return False, f"only {s.new_labelled_rows} new labelled rows"
    if s.live_auc is not None and s.baseline_auc - s.live_auc > max_auc_drop:
        return True, f"performance: AUC {s.live_auc:.3f} vs {s.baseline_auc:.3f}"
    if s.psi_max > psi_limit:
        return True, f"drift: max PSI {s.psi_max:.2f}"
    if age >= max_age_days:
        return True, f"schedule: model is {age} days old"
    return False, "healthy"

checks = [
    Status(date(2026, 12, 30), date(2026, 12, 20), 0.08, 0.861, 0.870, 12_000),
    Status(date(2026, 12, 30), date(2026, 12, 20), 0.31, None,  0.870, 12_000),
    Status(date(2026, 12, 30), date(2026, 12, 20), 0.10, 0.828, 0.870, 12_000),
    Status(date(2026, 12, 30), date(2026, 11, 25), 0.05, 0.866, 0.870, 40_000),
    Status(date(2026, 12, 30), date(2026, 12, 29), 0.40, 0.800, 0.870, 12_000),
]
for s in checks:
    print(should_retrain(s))
# (False, 'healthy')
# (True, 'drift: max PSI 0.31')
# (True, 'performance: AUC 0.828 vs 0.870')
# (True, 'schedule: model is 35 days old')
# (False, 'cooldown: trained 1 day(s) ago')
```
The last case looks bad (high drift, low AUC), but the model was retrained yesterday.
Instead of retraining again, that situation should page a human: something bigger
than normal decay is going on. The PSI limit of 0.25 follows the common rule of thumb
that values above it signal a large shift; tune all thresholds on your own history.

## Takeaway
Combine a performance trigger (when labels exist), a drift trigger (early warning)
and a schedule (safety net), protect them with minimum-data and cooldown rules, and
always gate promotion on beating the current model.
