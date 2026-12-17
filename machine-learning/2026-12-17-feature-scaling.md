# Feature Scaling: Standardization vs. Min-Max Normalization

**Date:** 2026-12-17 · **Category:** Machine Learning

## What it is
Feature scaling puts numeric features on comparable ranges before training.
The two most common methods:
- **Standardization** (`StandardScaler`): `z = (x − mean) / std` → mean 0, std 1.
- **Min-max normalization** (`MinMaxScaler`): `x' = (x − min) / (max − min)` → range 0 to 1.

## Why it matters
Many algorithms compare features using distances or gradients. If one feature runs
from 0 to 2,000 and another from 0 to 1, the big one dominates just because of its
units. Scaling often changes results a lot for these models.

## Key points
- **Needs scaling:** k-NN, k-means, SVM, PCA, linear/logistic regression with
  regularization, neural networks (also trains faster with gradient descent).
- **Doesn't really need it:** tree-based models (decision trees, random forests,
  gradient boosting), because they split on thresholds of one feature at a time.
- **Standardization** is a good default and copes better with outliers.
  **Min-max** is useful when you need a fixed range (e.g. pixel values, some neural nets),
  but a single extreme value squashes everything else.
- With heavy outliers, try `RobustScaler` (uses median and IQR).
- **Fit the scaler on training data only**, then apply it to validation/test data.
  Fitting on all the data leaks information from the test set.
- Put the scaler inside a `Pipeline` so cross-validation and deployment use exactly
  the same steps.

## Example: k-NN on the wine dataset
```python
from sklearn.datasets import load_wine
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler, MinMaxScaler

X, y = load_wine(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42, stratify=y
)

models = {
    "no scaling": KNeighborsClassifier(n_neighbors=5),
    "StandardScaler": make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5)),
    "MinMaxScaler": make_pipeline(MinMaxScaler(), KNeighborsClassifier(n_neighbors=5)),
}
for name, model in models.items():
    model.fit(X_train, y_train)            # scaler learns its stats from TRAIN only
    print(f"{name:15} test accuracy = {model.score(X_test, y_test):.3f}")
```
Output on my run:
```
no scaling      test accuracy = 0.722
StandardScaler  test accuracy = 0.944
MinMaxScaler    test accuracy = 0.963
```
Why: in this dataset "proline" ranges from about 278 to 1,680 while "magnesium" is
about 70 to 162 and several features are below 5. Without scaling, k-NN distances
are almost entirely about proline.

## Takeaway
Scale features for distance- and gradient-based models, skip it for tree models,
default to standardization, and always fit the scaler inside a pipeline on the
training data only.
