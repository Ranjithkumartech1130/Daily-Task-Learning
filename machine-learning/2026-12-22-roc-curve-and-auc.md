# ROC Curve and AUC: Judging a Classifier Across All Thresholds

**Date:** 2026-12-22 · **Category:** Machine Learning

## What it is
Most classifiers output a score or probability, and you turn it into a yes/no with a
threshold. The **ROC curve** plots the true positive rate (TPR, recall) against the false
positive rate (FPR) for every possible threshold. **AUC** (area under that curve) squeezes
the whole curve into one number between 0 and 1.

## Why it matters
Precision and recall describe one threshold. AUC tells you how well the model *ranks*
positives above negatives before you pick any threshold, which makes it a good way to
compare models. The curve itself helps you choose a sensible cut-off later.

## Key points
- **TPR = TP / (TP + FN)**: share of real positives you catch.
- **FPR = FP / (FP + TN)**: share of real negatives you wrongly flag.
- Lowering the threshold moves you up and to the right: more catches, more false alarms.
- **AUC = 0.5** means random ranking, **1.0** means perfect ranking, below 0.5 means the
  scores are inverted.
- Nice interpretation: AUC is the probability that a randomly chosen positive gets a
  higher score than a randomly chosen negative.
- AUC only cares about order, not calibration. A model with AUC 0.9 can still output
  badly calibrated probabilities.
- With heavy class imbalance, ROC-AUC can look optimistic because FPR has a huge
  denominator. Check **PR-AUC** (average precision) too.
- Pick the operating threshold from costs (what a missed case vs. a false alarm costs).
  Youden's J (max of TPR − FPR) is a simple default when costs are unknown.

## Example
```python
import numpy as np
from sklearn.metrics import roc_auc_score, roc_curve

y = np.array([0, 0, 1, 0, 1, 1, 0, 1, 0, 1])
scores = np.array([0.10, 0.30, 0.35, 0.40, 0.55, 0.60, 0.65, 0.80, 0.20, 0.90])

for t in (0.25, 0.5, 0.7):
    pred = scores >= t
    tpr = (pred & (y == 1)).sum() / (y == 1).sum()
    fpr = (pred & (y == 0)).sum() / (y == 0).sum()
    print(f"threshold={t:.2f}  TPR={tpr:.2f}  FPR={fpr:.2f}")

# AUC as "probability a random positive outranks a random negative"
pos, neg = scores[y == 1], scores[y == 0]
pairs = [(p > n) + 0.5 * (p == n) for p in pos for n in neg]
print(f"pairwise AUC : {np.mean(pairs):.2f}")
print(f"sklearn AUC  : {roc_auc_score(y, scores):.2f}")

fpr, tpr, thr = roc_curve(y, scores)
best = np.argmax(tpr - fpr)              # Youden's J statistic
print(f"best threshold: {thr[best]:.2f} (TPR={tpr[best]:.2f}, FPR={fpr[best]:.2f})")
```
Output:
```
threshold=0.25  TPR=1.00  FPR=0.60
threshold=0.50  TPR=0.80  FPR=0.20
threshold=0.70  TPR=0.40  FPR=0.00
pairwise AUC : 0.84
sklearn AUC  : 0.84
best threshold: 0.55 (TPR=0.80, FPR=0.20)
```
The hand-counted pairwise AUC matches scikit-learn exactly, which shows the "ranking"
meaning of AUC is not just an analogy.

## Takeaway
Use ROC-AUC to compare how well models rank cases, PR-AUC when positives are rare, and
then choose the actual threshold from the business cost of false alarms vs. misses.
