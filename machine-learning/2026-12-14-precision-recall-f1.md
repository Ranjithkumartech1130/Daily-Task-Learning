# Precision, Recall and F1 Score

**Date:** 2026-12-14 · **Category:** Machine Learning

## What it is
Three metrics for judging a classifier, all built from the **confusion matrix**:

| | Predicted positive | Predicted negative |
|---|---|---|
| **Actually positive** | True Positive (TP) | False Negative (FN) |
| **Actually negative** | False Positive (FP) | True Negative (TN) |

- **Precision** = TP / (TP + FP): of everything I flagged, how much was right?
- **Recall** = TP / (TP + FN): of everything I should have flagged, how much did I catch?
- **F1** = 2 · P · R / (P + R): the harmonic mean, high only when both are high.

## Why it matters
Accuracy lies on imbalanced data. If 1% of transactions are fraud, a model that
always says "not fraud" is 99% accurate and completely useless. Precision and
recall show what is actually happening with the rare class you care about.

## Key points
- **Trade-off**: lowering the decision threshold catches more positives (recall up)
  but also raises more false alarms (precision down).
- **Pick the metric from the cost of mistakes**:
  - Cancer screening, fraud alerts: missing a case is costly, so favour **recall**.
  - Spam filter, auto-ban systems: a false alarm hurts a real user, so favour **precision**.
- F1 treats both equally. If one matters more, use F-beta (beta > 1 weights recall).
- For multi-class problems, compute per class, then average: **macro** (each class
  equal) or **weighted** (by class size).
- Always look at the confusion matrix itself, not just one summary number.

## Example: computing it by hand and checking with scikit-learn
```python
from sklearn.metrics import precision_score, recall_score, f1_score

y_true = [1, 0, 1, 1, 0, 0, 1, 0, 0, 1]
y_pred = [1, 0, 0, 1, 0, 1, 1, 0, 0, 0]

tp = sum(t == 1 and p == 1 for t, p in zip(y_true, y_pred))
fp = sum(t == 0 and p == 1 for t, p in zip(y_true, y_pred))
fn = sum(t == 1 and p == 0 for t, p in zip(y_true, y_pred))

precision = tp / (tp + fp)
recall = tp / (tp + fn)
f1 = 2 * precision * recall / (precision + recall)
print(f"TP={tp} FP={fp} FN={fn}")                       # TP=3 FP=1 FN=2
print(f"precision={precision:.2f} recall={recall:.2f} f1={f1:.2f}")
# precision=0.75 recall=0.60 f1=0.67

# Same numbers from the library
print(round(precision_score(y_true, y_pred), 2),        # 0.75
      round(recall_score(y_true, y_pred), 2),           # 0.6
      round(f1_score(y_true, y_pred), 2))               # 0.67
```
Reading it: when this model says "positive" it is right 3 times out of 4, but it
misses 2 of the 5 real positives.

## Takeaway
Never report accuracy alone on imbalanced data. Decide whether a missed positive
or a false alarm is worse, tune the threshold for that, and report precision,
recall and F1 together with the confusion matrix.

## Further example: moving the threshold
Most classifiers output a score, and "positive" just means score ≥ threshold. Sweeping
the threshold on the same predictions shows the precision–recall trade-off directly:
```python
import numpy as np
from sklearn.metrics import precision_score, recall_score, f1_score

y_true = np.array([1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0])
scores = np.array([0.95, 0.85, 0.70, 0.45, 0.30, 0.80, 0.55, 0.40, 0.25, 0.20, 0.10, 0.05])

for t in [0.9, 0.6, 0.35, 0.2]:
    y_pred = (scores >= t).astype(int)
    p = precision_score(y_true, y_pred, zero_division=0)
    r = recall_score(y_true, y_pred)
    f = f1_score(y_true, y_pred)
    print(f"threshold={t:.2f}  flagged={y_pred.sum():2}  precision={p:.2f}  recall={r:.2f}  f1={f:.2f}")
```
Output:
```
threshold=0.90  flagged= 1  precision=1.00  recall=0.20  f1=0.33
threshold=0.60  flagged= 4  precision=0.75  recall=0.60  f1=0.67
threshold=0.35  flagged= 7  precision=0.57  recall=0.80  f1=0.67
threshold=0.20  flagged=10  precision=0.50  recall=1.00  f1=0.67
```
Three thresholds give the **same F1** but behave very differently: 0.60 flags 4 cases
with few false alarms, 0.20 catches every positive but flags 10, so 2.5x the review work. F1
can't choose between them; the cost of a missed case vs. a false alarm can. Pick the
threshold on a validation set (`precision_recall_curve` gives every possible one), never
on the test set.
