# Handling Class Imbalance: Class Weights, Resampling and Threshold Tuning

**Date:** 2026-12-20 · **Category:** Machine Learning

## What it is
A dataset is *imbalanced* when one class is much rarer than the other: fraud (under 1%),
churn (a few %), disease screening, defect detection. Standard training and the default
0.5 decision threshold tend to favour the majority class, so the model rarely predicts
the rare class you actually care about.

## Why it matters
With 2% positives, a model that always says "no" is 98% accurate and completely useless.
Knowing how to measure and fix this is a core skill for any real classification project.

## Key points
- **Use the right metrics.** Ignore plain accuracy. Look at precision, recall, F1 and
  PR-AUC (average precision) for the rare class.
- **Split with `stratify=y`** so train and test keep the same class ratio.
- **Class weights** (`class_weight="balanced"`) make mistakes on the rare class cost more
  during training. Usually raises recall and lowers precision.
- **Resampling:** oversample the minority (random or SMOTE from `imbalanced-learn`) or
  undersample the majority. Only resample the *training* data, never the test set, and do
  it inside cross-validation folds to avoid leakage.
- **Threshold tuning:** keep the model, but move the cut-off from 0.5 to the value that
  gives the precision/recall trade-off the business needs. Choose it on a validation set,
  not the test set.
- These tools move you along the precision–recall trade-off; they do not create signal.
  Better features usually help more than any rebalancing trick.

## Example
```python
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import precision_score, recall_score, average_precision_score
from sklearn.model_selection import train_test_split

# about 2% positives, like fraud or churn
X, y = make_classification(n_samples=20_000, n_features=10, n_informative=4,
                           n_clusters_per_class=1, weights=[0.98], flip_y=0,
                           random_state=42)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.25,
                                          stratify=y, random_state=42)

def report(name, model, threshold=0.5):
    proba = model.predict_proba(X_te)[:, 1]
    pred = (proba >= threshold).astype(int)
    print(f"{name:<15} precision={precision_score(y_te, pred, zero_division=0):.2f} "
          f"recall={recall_score(y_te, pred):.2f} "
          f"PR-AUC={average_precision_score(y_te, proba):.2f}")

plain = LogisticRegression(max_iter=1000).fit(X_tr, y_tr)
weighted = LogisticRegression(max_iter=1000, class_weight="balanced").fit(X_tr, y_tr)

print(f"accuracy of always-0: {1 - y_te.mean():.3f}")
report("plain @0.5", plain)
report("balanced @0.5", weighted)
report("plain @0.2", plain, threshold=0.2)
```
Output (scikit-learn 1.9):
```
accuracy of always-0: 0.980
plain @0.5      precision=0.95 recall=0.18 PR-AUC=0.51
balanced @0.5   precision=0.07 recall=0.81 PR-AUC=0.12
plain @0.2      precision=0.72 recall=0.47 PR-AUC=0.51
```
What this shows: the plain model is very precise but misses 82% of positives. Class
weights catch 81% of them but most alerts are false. Here, simply lowering the threshold on
the plain model gives a much more balanced result, and it keeps the better ranking
quality (PR-AUC). On another dataset weights or resampling may win, so compare them.

## Takeaway
Measure with precision, recall and PR-AUC, not accuracy. Try threshold tuning first since
it is cheap, then class weights or resampling, and always judge them on an untouched,
stratified test set.
