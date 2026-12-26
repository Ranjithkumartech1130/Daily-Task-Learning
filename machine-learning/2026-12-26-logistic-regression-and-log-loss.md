# Logistic Regression, the Sigmoid and Log Loss

**Date:** 2026-12-26 · **Category:** Machine Learning

## What it is
**Logistic regression** is a linear model for **binary classification**. It computes a
weighted sum of the features, `z = b + w1*x1 + w2*x2 + ...`, then squashes `z` through the
**sigmoid** function `σ(z) = 1 / (1 + e^(-z))` so the output lands between 0 and 1 and can
be read as a probability: "how likely is this row to be class 1?"

## Why it matters
- It is the standard baseline for any yes/no problem (churn, spam, fraud, pass/fail).
  If a fancy model can't beat it, the fancy model isn't worth shipping.
- It is fast, needs little data and its weights are interpretable: a positive weight
  pushes the probability up, a negative one pushes it down.
- The loss it uses, **log loss** (binary cross-entropy), is the same loss used to train
  the output layer of most neural-network classifiers.

## Key points
- **Sigmoid:** `σ(0) = 0.5`, large positive `z` → close to 1, large negative `z` → close to 0.
- **Decision boundary:** predict class 1 when `p ≥ 0.5`, i.e. when `z ≥ 0`. You can move the
  threshold later (see the ROC/AUC note) without retraining.
- **Log loss:** `L = -mean( y·log(p) + (1-y)·log(1-p) )`. A confident wrong answer
  (p = 0.99 when y = 0) is punished very heavily; a confident right answer costs almost nothing.
- **Training:** log loss is convex for logistic regression, so gradient descent finds the
  single best solution. The gradient has a neat form: `Xᵀ(p - y) / n`.
- **Odds view:** `z` is the log-odds. Increasing a feature by 1 multiplies the odds of
  class 1 by `e^w`.
- In scikit-learn, `LogisticRegression` applies L2 regularisation by default (`C=1.0`;
  smaller `C` = stronger regularisation). Scale features first so the penalty is fair.

## Example: training from scratch with NumPy
```python
import numpy as np

rng = np.random.default_rng(42)
# Hours studied -> passed (1) or failed (0), with some noise
hours = rng.uniform(0, 10, 200)
passed = (hours + rng.normal(0, 1.5, 200) > 5).astype(float)

X = np.column_stack([np.ones_like(hours), hours])   # add bias column
w = np.zeros(2)

def sigmoid(z):
    return 1 / (1 + np.exp(-z))

def log_loss(y, p, eps=1e-12):
    p = np.clip(p, eps, 1 - eps)                     # avoid log(0)
    return -np.mean(y * np.log(p) + (1 - y) * np.log(1 - p))

lr = 0.1
for step in range(5001):
    p = sigmoid(X @ w)
    grad = X.T @ (p - passed) / len(passed)   # gradient of log loss
    w -= lr * grad
    if step % 1000 == 0:
        print(f"step {step:4d}  loss={log_loss(passed, p):.3f}")

b, slope = w
print(f"P(pass | 3h) = {sigmoid(b + slope * 3):.2f}")   # 0.07
print(f"P(pass | 7h) = {sigmoid(b + slope * 7):.2f}")   # 0.96
print(f"50% boundary at {-b / slope:.2f} hours")       # 4.78
```
Loss starts at 0.693 (that is `log 2`, the cost of always guessing 0.5) and falls to about
0.22. The learned boundary (~4.8 hours) is close to the true rule of 5 hours used to make
the data. `sklearn.linear_model.LogisticRegression` reaches nearly the same weights in
one line; writing it by hand once shows there is no magic inside.

## Takeaway
Logistic regression = linear score → sigmoid → probability, trained by minimising log
loss. Start every binary classification project with it as the baseline.
