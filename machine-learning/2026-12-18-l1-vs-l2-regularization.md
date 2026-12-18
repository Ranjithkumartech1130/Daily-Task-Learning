# L1 vs. L2 Regularization (Lasso and Ridge)

**Date:** 2026-12-18 · **Category:** Machine Learning

## What it is
Regularization adds a penalty on the size of a model's weights to the loss it minimizes,
so the model prefers simpler solutions.
- **L2 (Ridge):** loss + `alpha * Σ w²` → shrinks all weights towards zero, but rarely to exactly zero.
- **L1 (Lasso):** loss + `alpha * Σ |w|` → pushes many weights to **exactly zero**, so it also selects features.
- **Elastic Net:** a mix of both (`l1_ratio` controls the balance).

## Why it matters
With many features and few rows, a plain linear model fits the noise in the training set
and does badly on new data (overfitting). A penalty trades a little training accuracy
for much better generalization. L1 also gives a smaller, easier-to-explain model.

## Key points
- `alpha` is the strength of the penalty: `0` = no regularization, larger = simpler model.
  Tune it with cross-validation (`RidgeCV`, `LassoCV`).
- **Scale features first.** The penalty treats all weights the same, so a feature measured
  in large units gets an unfair advantage. Put a `StandardScaler` in the pipeline.
- **Ridge** is a good default when most features carry some signal, and it handles
  correlated features well (it spreads weight across them).
- **Lasso** is useful when you suspect only a few features matter. With strongly
  correlated features it tends to keep one and drop the others somewhat arbitrarily;
  Elastic Net is more stable there.
- Same idea elsewhere: `LogisticRegression(penalty="l1"/"l2", C=...)` (note `C = 1/alpha`,
  so a *smaller* `C` means *stronger* regularization), and weight decay in neural networks.

## Example: 50 features, only 5 useful
```python
import numpy as np
from sklearn.datasets import make_regression
from sklearn.linear_model import LinearRegression, Ridge, Lasso
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

# 80 rows, 50 features, but only 5 actually affect y
X, y = make_regression(n_samples=80, n_features=50, n_informative=5,
                       noise=20.0, random_state=0)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=0)

models = {
    "OLS (no penalty)": LinearRegression(),
    "Ridge (L2, alpha=5)": Ridge(alpha=5.0),
    "Lasso (L1, alpha=2)": Lasso(alpha=2.0),
}
for name, reg in models.items():
    model = make_pipeline(StandardScaler(), reg).fit(X_train, y_train)
    coef = model[-1].coef_
    print(f"{name:22} test R2={model.score(X_test, y_test):.3f}  "
          f"zero coefs={np.sum(np.abs(coef) < 1e-6):2d}/50")
```
Output on my run (scikit-learn 1.9):
```
OLS (no penalty)       test R2=0.683  zero coefs= 0/50
Ridge (L2, alpha=5)    test R2=0.840  zero coefs= 0/50
Lasso (L1, alpha=2)    test R2=0.973  zero coefs=26/50
```
With 56 training rows and 50 features, plain least squares overfits. Ridge helps by
shrinking everything; Lasso helps most here because the true signal is sparse, and it
drops 26 useless features on its own.

## Takeaway
Regularize linear models by default. Use Ridge (L2) as the safe choice, Lasso (L1) when
you expect few relevant features or want automatic feature selection, Elastic Net when
features are correlated. Always scale first and tune `alpha` with cross-validation.
