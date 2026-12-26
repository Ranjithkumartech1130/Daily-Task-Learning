# The Bias–Variance Tradeoff

**Date:** 2026-12-13 · **Category:** Machine Learning

## What it is
A model's expected error on new data splits into three parts:

```
Expected error = Bias² + Variance + Irreducible noise
```

- **Bias**: error from wrong assumptions (model too simple). Leads to **underfitting**.
- **Variance**: error from sensitivity to the particular training set (model too
  flexible). Leads to **overfitting**.
- **Noise**: randomness in the data that no model can remove.

## How to diagnose it
| Training error | Validation error | Diagnosis | Fix |
|---|---|---|---|
| High | High | High bias | Bigger model, more features, less regularisation |
| Low | High | High variance | More data, regularisation, simpler model, early stopping |
| Low | Low (close) | Good fit | Ship it, keep monitoring |

## Example: polynomial degree
```python
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import cross_val_score
import numpy as np

rng = np.random.default_rng(0)
X = np.sort(rng.uniform(0, 1, 40)).reshape(-1, 1)
y = np.sin(2 * np.pi * X).ravel() + rng.normal(0, 0.2, 40)

for degree in [1, 4, 15]:
    model = make_pipeline(PolynomialFeatures(degree), LinearRegression())
    mse = -cross_val_score(model, X, y, cv=5, scoring="neg_mean_squared_error").mean()
    print(f"degree={degree:2d}  CV MSE={mse:.3f}")
# degree 1 underfits (high bias), 15 overfits (high variance), ~4 is the sweet spot
```

## Tools that move the balance
- **Regularisation** (L1/L2, dropout, weight decay): lowers variance.
- **Ensembles**: bagging/random forests lower variance; boosting lowers bias.
- **More data**: the most reliable way to lower variance.
- **Learning curves**: plot train and validation error against training size to see which problem you have.

## Takeaway
Always compare training and validation error before tuning anything. The gap tells you which direction to move.

## Practice questions
1. Training accuracy is 99% and validation accuracy is 71%. Bias or variance problem, and what are two things to try?
2. Both training and validation error are high and close together. Will collecting more data help?
3. Why does a random forest usually have lower variance than a single deep decision tree?
4. You raise the L2 regularisation strength a lot. What happens to bias and variance?

<details>
<summary>Answers</summary>

1. High **variance** (overfitting): the gap is large. Try more training data, stronger regularisation, a simpler model, or early stopping.
2. Usually **no**. That pattern is high bias: the model is too simple to fit even the training data. Add features, use a more flexible model or reduce regularisation first.
3. It averages many trees trained on different bootstrap samples (and random feature subsets). Their individual errors partly cancel out, so predictions change less from one training set to another.
4. Variance goes **down** (weights are pushed toward zero, so the model is less flexible) and bias goes **up**. Too much and the model underfits.
</details>
