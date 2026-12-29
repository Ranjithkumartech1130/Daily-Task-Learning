# Monitoring Model Quality When Labels Arrive Late

**Date:** 2026-12-29 · **Category:** MLOps

## What it is
To measure a model's accuracy in production you need the true outcome (the label) for
each prediction. In many products that outcome arrives **days or months later**:
- Loan default: known only after repayments are due.
- Fraud: confirmed after a chargeback, often weeks later.
- Churn: known only when the subscription period ends.

Delayed-label monitoring is the practice of watching the model in the meantime with
**proxy signals**, and then computing real metrics once labels catch up.

## Why it matters
- If you only look at accuracy, a broken model can run for weeks before anyone
  notices.
- Accuracy computed on the few labels that arrived early can be biased (for example,
  fraud that is caught quickly may be the easy kind).
- Knowing how complete your labels are stops people from reading too much into a
  metric based on a handful of rows.

## Key points
- **Log every prediction** with an ID, timestamp, model version, inputs and score.
  Without the ID you can't join labels later.
- **Proxy signals available immediately:**
  - input data drift (feature distributions vs. training data);
  - prediction drift (the share of "high risk" scores, or mean score, moving);
  - business signals that come sooner, such as a missed first payment.
- **Join labels by prediction ID** as they arrive and compute metrics per *prediction
  date*, not per label date.
- Always report **label coverage** (labelled / total) next to each metric, and only
  alert on accuracy once coverage passes a threshold you choose.
- Expect a "maturity window": a day's metrics are final only after the full label delay
  has passed.

## Example
```python
from collections import defaultdict
from datetime import date

# predictions logged at serving time: (pred_id, day, predicted_default_prob)
predictions = [
    ("p1", date(2026, 12, 1), 0.10), ("p2", date(2026, 12, 1), 0.80),
    ("p3", date(2026, 12, 1), 0.30), ("p4", date(2026, 12, 2), 0.70),
    ("p5", date(2026, 12, 2), 0.20), ("p6", date(2026, 12, 2), 0.90),
    ("p7", date(2026, 12, 3), 0.60), ("p8", date(2026, 12, 3), 0.85),
]
# ground truth arrives weeks later, and only for some predictions so far
labels = {"p1": 0, "p2": 1, "p3": 1, "p4": 1, "p5": 0}

by_day = defaultdict(list)
for pid, day, prob in predictions:
    by_day[day].append((pid, prob))

print("day         n  mean_prob  labelled  accuracy")
for day in sorted(by_day):
    rows = by_day[day]
    mean_prob = sum(p for _, p in rows) / len(rows)        # proxy: available now
    joined = [(p >= 0.5, labels[pid]) for pid, p in rows if pid in labels]
    coverage = len(joined) / len(rows)
    acc = (sum(int(pred) == y for pred, y in joined) / len(joined)) if joined else None
    acc_txt = f"{acc:.2f}" if acc is not None else "pending"
    print(f"{day}  {len(rows)}  {mean_prob:9.2f}  {coverage:8.0%}  {acc_txt:>8}")
```
Output:
```
day         n  mean_prob  labelled  accuracy
2026-12-01  3       0.40      100%      0.67
2026-12-02  3       0.60       67%      1.00
2026-12-03  2       0.72        0%   pending
```
The mean score is climbing day by day, which is an early warning even though
2026-12-03 has no labels yet. The 1.00 accuracy on 2026-12-02 is based on only two of
three rows, which is why coverage sits next to it.

## Takeaway
Log predictions with IDs, watch input and prediction drift while you wait, join labels
by prediction date when they arrive, and never show an accuracy number without its
label coverage.
