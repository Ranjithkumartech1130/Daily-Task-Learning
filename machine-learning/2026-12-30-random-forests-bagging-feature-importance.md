# Random Forests: Bagging, OOB Score and Feature Importance

**Date:** 2026-12-30 · **Category:** Machine Learning

## What it is
A **random forest** is a group of decision trees whose votes are combined. Each tree
is trained on a **bootstrap sample** (rows drawn at random *with replacement*) and, at
every split, only looks at a **random subset of features**. For classification the
forest takes the majority vote (scikit-learn averages the predicted probabilities);
for regression it averages the predictions.

Training many models on resampled data and averaging them is called **bagging**
(bootstrap aggregating).

## Why it matters
- A single deep tree memorises its training data (high variance). Averaging many
  different trees cancels much of that noise without adding much bias.
- Forests work well on tabular data with almost no tuning, need no feature scaling
  and handle mixed feature types, so they are a strong first baseline.
- They come with a free validation estimate (OOB score) and feature importances.

## How it works / key points
- **Two sources of randomness**: bootstrap rows + random features per split
  (`max_features`, default `"sqrt"` for classifiers). The feature sampling stops one
  strong feature from making every tree look the same.
- **More trees rarely hurt accuracy**; they just cost time. Accuracy flattens out
  after a few hundred trees.
- **Out-of-bag (OOB) score**: each bootstrap sample leaves out about 37% of rows
  (on average (1 - 1/n)^n ≈ e^-1). Scoring each row with only the trees that never
  saw it gives a validation score without a separate split.
- **Impurity-based importance** (`feature_importances_`) is fast but biased towards
  high-cardinality features and is computed on training data.
- **Permutation importance** shuffles one column on held-out data and measures how
  much the score drops. It is slower but more trustworthy.
- Correlated features **share** importance: if two columns carry the same signal,
  shuffling one barely hurts, so both can look unimportant.
- Main knobs: `n_estimators`, `max_depth` / `min_samples_leaf` (limit tree size),
  `max_features`, and `class_weight` for imbalanced data.

## Example: tree vs. forest on a real dataset
```python
from sklearn.datasets import load_breast_cancer
from sklearn.ensemble import RandomForestClassifier
from sklearn.inspection import permutation_importance
from sklearn.model_selection import cross_val_score, train_test_split
from sklearn.tree import DecisionTreeClassifier

X, y = load_breast_cancer(return_X_y=True, as_frame=True)

tree = DecisionTreeClassifier(random_state=0)
forest = RandomForestClassifier(n_estimators=300, oob_score=True,
                                n_jobs=-1, random_state=0)

for name, model in [("single tree", tree), ("random forest", forest)]:
    scores = cross_val_score(model, X, y, cv=5, scoring="accuracy")
    print(f"{name:13s} accuracy {scores.mean():.3f} ± {scores.std():.3f}")
# single tree   accuracy 0.917 ± 0.016
# random forest accuracy 0.963 ± 0.022

X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.25,
                                          stratify=y, random_state=0)
forest.fit(X_tr, y_tr)
print(f"OOB score: {forest.oob_score_:.3f}  test score: {forest.score(X_te, y_te):.3f}")
# OOB score: 0.962  test score: 0.944

perm = permutation_importance(forest, X_te, y_te, n_repeats=10, random_state=0)
for imp, col in sorted(zip(perm.importances_mean, X.columns), reverse=True)[:3]:
    print(f"{imp:.4f}  {col}")
# 0.0084  worst perimeter
# 0.0084  worst area
# 0.0070  worst concave points
```
The forest beats the single tree by about 4.6 points with no tuning, and the OOB
score is close to the held-out test score. The permutation importances are small
because this dataset has many strongly correlated size features ("radius",
"perimeter", "area"): shuffling one leaves the others to carry the signal.

## Takeaway
Random forest = many decorrelated trees + averaging. Use it as a strong tabular
baseline, read the OOB score as a quick validation check, and prefer permutation
importance on held-out data, keeping in mind that correlated features split the credit.
