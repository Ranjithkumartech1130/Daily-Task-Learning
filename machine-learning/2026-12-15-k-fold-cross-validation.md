# K-Fold Cross-Validation and Avoiding Data Leakage

**Date:** 2026-12-15 · **Category:** Machine Learning

## What it is
K-fold cross-validation splits the training data into `k` equal parts (folds).
The model is trained `k` times, each time on `k-1` folds and evaluated on the
remaining fold. You report the **mean and spread** of the `k` scores.

## Why it matters
A single train/test split can be lucky or unlucky, especially on small datasets.
Cross-validation gives a more reliable estimate of how the model will perform on
unseen data and shows how stable it is (a large spread is a warning sign). It is
also the standard way to compare models and tune hyperparameters.

## Key points
- Common choice: `k = 5` or `10`. More folds = less bias, more compute.
- **Stratified K-Fold** keeps the class ratio the same in every fold; use it for
  classification, especially with imbalanced classes.
- **Shuffle** unless the order matters. For time series, use `TimeSeriesSplit`
  instead, so you never train on the future and test on the past.
- If one user/patient has several rows, use `GroupKFold` so the same group is not
  in both training and validation folds.
- **Data leakage**: if you scale, impute or select features on the *whole* dataset
  before splitting, information from validation folds leaks into training and scores
  look better than reality. Put preprocessing inside a **Pipeline** so it is fit on
  each training fold only.
- Keep a final hold-out **test set** that cross-validation never touches.

## Example: leak-free 5-fold CV with scikit-learn
```python
from sklearn.datasets import load_breast_cancer
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = load_breast_cancer(return_X_y=True)

# Scaler is inside the pipeline, so it is fit on each training fold only
model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X, y, cv=cv, scoring="f1")

print("F1 per fold:", scores.round(3))
print(f"Mean F1: {scores.mean():.3f} ± {scores.std():.3f}")
```
Sample output: `F1 per fold: [0.979 0.959 0.973 0.993 0.993]` and
`Mean F1: 0.979 ± 0.013`. The same `model` and `cv` objects plug straight into
`GridSearchCV` for hyperparameter tuning.

## Takeaway
Use cross-validation instead of trusting one split, pick the splitter that matches
your data (stratified, grouped or time-based), and wrap all preprocessing in a
Pipeline so no information leaks from validation data into training.

## Common mistakes
- **Tuning on the CV score and reporting it as final.** After trying many
  hyperparameter settings, the best CV score is optimistic. Report the score on the
  untouched test set, or use nested cross-validation.
- **Oversampling before splitting.** Running SMOTE or duplicating minority rows on
  the full dataset puts copies of the same row in training and validation folds.
  Resample inside the pipeline (e.g. `imblearn.pipeline.Pipeline`), per training fold.
- **Shuffled K-fold on time series.** The model trains on next month and is tested
  on last month, so scores look great and production results don't. Use
  `TimeSeriesSplit`.
- **Ignoring the spread.** Folds scoring 0.95, 0.94 and 0.71 average to 0.87, but
  that one bad fold may mean a data issue or a model that only works for some users.
  Look at per-fold scores, not just the mean.
- **Comparing models on different splits.** Fix `random_state` and pass the same
  `cv` object to every model so differences come from the model, not the folds.
