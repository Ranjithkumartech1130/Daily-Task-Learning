# Gradient Boosting: Building a Model from Small Trees That Fix Errors

**Date:** 2026-12-31 · **Category:** Machine Learning

## What it is
**Gradient boosting** builds an ensemble of small decision trees **one after
another**. Each new tree is trained to predict the errors (residuals) that the
current ensemble still makes, and its prediction is added with a small weight
(the **learning rate**). Libraries like XGBoost, LightGBM, CatBoost and
scikit-learn's `HistGradientBoosting*` are all versions of this idea.

## Why it matters
- Boosted trees are often the strongest model for **tabular data** (rows and
  columns from a database), which is most real business data.
- Understanding the mechanism explains the key hyperparameters and why boosting
  can overfit while a random forest usually doesn't.

## How it works / key points
- **Bagging vs boosting**: a random forest trains deep trees *independently* and
  averages them (reduces variance). Boosting trains shallow trees *sequentially*,
  each correcting the last (reduces bias).
- For squared error, the negative gradient of the loss is just `y - prediction`,
  so "fit the gradient" = "fit the residuals". Other losses (log loss for
  classification) use their own gradients, same loop.
- **Learning rate × number of trees** go together: a smaller learning rate needs
  more trees but usually generalises better.
- **max_depth** (often 2–6) controls how much interaction each tree can capture.
- More trees **can** overfit, unlike a forest. Use **early stopping** on a
  validation set to pick the number of trees.
- Subsampling rows (`subsample < 1`) adds randomness and often helps.

## Example: boosting by hand, then with scikit-learn
```python
import numpy as np
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeRegressor

rng = np.random.default_rng(0)
X = rng.uniform(0, 6, size=(500, 1))
y = np.sin(X[:, 0]) + rng.normal(0, 0.2, size=500)
X_tr, X_te, y_tr, y_te = train_test_split(X, y, random_state=0)

# boosting by hand: each depth-2 tree fits the current residuals
lr, n_rounds = 0.1, 100
pred_tr = np.full_like(y_tr, y_tr.mean())     # start from the mean
pred_te = np.full_like(y_te, y_tr.mean())
for m in range(1, n_rounds + 1):
    residuals = y_tr - pred_tr                 # negative gradient of squared error
    tree = DecisionTreeRegressor(max_depth=2).fit(X_tr, residuals)
    pred_tr += lr * tree.predict(X_tr)
    pred_te += lr * tree.predict(X_te)
    if m in (1, 10, 50, 100):
        print(f"round {m:3d}: test MSE {mean_squared_error(y_te, pred_te):.4f}")

# the same idea in scikit-learn, with early stopping
gbr = GradientBoostingRegressor(
    n_estimators=1000, learning_rate=0.1, max_depth=2,
    validation_fraction=0.2, n_iter_no_change=10, random_state=0,
).fit(X_tr, y_tr)
print("sklearn trees used:", gbr.n_estimators_)
print(f"sklearn test MSE: {mean_squared_error(y_te, gbr.predict(X_te)):.4f}")
```
Output (scikit-learn 1.9):
```
round   1: test MSE 0.4992
round  10: test MSE 0.1483
round  50: test MSE 0.0451
round 100: test MSE 0.0436
sklearn trees used: 72
sklearn test MSE: 0.0473
```
The noise variance is 0.04 (σ = 0.2), so a test MSE near 0.04 means the model has
learned the sine curve and little else. Early stopping halted at 72 of the allowed
1,000 trees.

## Takeaway
Gradient boosting = start with a simple guess, then keep adding small trees that
predict what is still wrong, each scaled by a learning rate. Tune learning rate,
tree depth and the number of trees together, and let early stopping choose the last.
