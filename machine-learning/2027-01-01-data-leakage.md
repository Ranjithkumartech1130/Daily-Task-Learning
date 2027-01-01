# Data Leakage: When Your Validation Score Is Too Good to Be True

**Date:** 2027-01-01 · **Category:** Machine Learning

## What it is
**Data leakage** happens when information that would not be available at prediction
time sneaks into training or evaluation. The model looks great in validation and then
performs much worse in production, because it learned from something it will never
see again.

Two common forms:
- **Target leakage**: a feature is a consequence of the label (e.g. `refund_issued`
  used to predict `order_will_be_returned`).
- **Train–test contamination**: a preprocessing step (scaling, imputation, feature
  selection, oversampling) was fitted on the **whole dataset** before splitting, so
  the test rows influenced training.

## Why it matters
- Leakage gives you a wrong number, and every decision built on that number is wrong
  too (model choice, launch decision, expected business impact).
- It is silent: no error, no warning, just an optimistic score.

## Key points
- **Split first, then fit anything.** Every `fit` (scaler, imputer, encoder, selector)
  should see only training rows. In scikit-learn, put the steps inside a `Pipeline`
  so `cross_val_score` re-fits them in every fold.
- **Ask "would I know this at prediction time?"** for each feature. Timestamps help:
  a feature recorded after the event you predict is a leak.
- **Time series need time-based splits.** Random splits let the model peek at the
  future; use `TimeSeriesSplit` or a cut-off date.
- **Group related rows.** Several rows from the same customer or patient should stay
  on the same side of the split (`GroupKFold`), or the model memorises the person.
- **Duplicates** across train and test inflate scores; de-duplicate before splitting.
- **Red flags**: one feature dominating importance, or accuracy far above what
  domain experts expect.

## Example: feature selection before vs. inside cross-validation
The labels below are pure noise, so the honest accuracy should be about 50%.
```python
import numpy as np
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import make_pipeline

rng = np.random.default_rng(0)
X = rng.normal(size=(100, 5000))      # 5,000 random features
y = rng.integers(0, 2, size=100)      # random labels: nothing to learn

# WRONG: choose the "best" features using all rows, then cross-validate
X_top = SelectKBest(f_classif, k=20).fit_transform(X, y)
leaky = cross_val_score(LogisticRegression(max_iter=1000), X_top, y, cv=5)

# RIGHT: feature selection happens inside each training fold
pipe = make_pipeline(SelectKBest(f_classif, k=20), LogisticRegression(max_iter=1000))
honest = cross_val_score(pipe, X, y, cv=5)

print(f"leaky CV accuracy:  {leaky.mean():.2f}")
print(f"honest CV accuracy: {honest.mean():.2f}")
```
Output:
```
leaky CV accuracy:  0.85
honest CV accuracy: 0.48
```
The leaky version "found" features that happen to correlate with the labels of the
test folds too, because it picked them while looking at those folds.

## Takeaway
If a preprocessing step learns anything from data, fit it on training rows only,
ideally inside a pipeline. For every feature, check that it exists before the moment
you predict. A score that seems too good usually is.
