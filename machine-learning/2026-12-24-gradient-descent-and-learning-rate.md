# Gradient Descent and Choosing the Learning Rate

**Date:** 2026-12-24 · **Category:** Machine Learning

## What it is
**Gradient descent** is the algorithm most ML models use to learn. It starts with some
parameter values, measures the loss (how wrong the predictions are), computes the
**gradient** (the direction in which the loss grows fastest) and takes a small step the
opposite way. Repeat until the loss stops falling. The **learning rate** is the size of
that step.

## Why it matters
Linear regression, logistic regression and every neural network are trained this way. The
learning rate is often the single most important hyperparameter: too small and training
crawls; too large and the loss bounces around or explodes to infinity.

## How it works
For a line `y_hat = w·x + b` with mean squared error `MSE = mean((y_hat - y)²)`:
- `dMSE/dw = (2/n) · Σ (y_hat - y) · x`
- `dMSE/db = (2/n) · Σ (y_hat - y)`
- Update: `w ← w - lr · dMSE/dw`, `b ← b - lr · dMSE/db`

Variants:
- **Batch** GD uses all rows per step (stable, slow on big data).
- **Stochastic** GD uses one row per step (noisy, cheap).
- **Mini-batch** GD uses e.g. 32–512 rows per step; this is the standard for deep learning.
- Optimisers like **momentum** and **Adam** adapt the step using past gradients, and
  **learning-rate schedules** (warm-up, decay) change it during training.

Practical tips: scale your features first (unscaled features force a tiny learning rate),
plot the loss per epoch, and try learning rates on a log scale (0.0001, 0.001, 0.01, 0.1).

## Example
```python
import numpy as np

rng = np.random.default_rng(0)
X = rng.uniform(0, 10, size=100)
y = 3 * X + 4 + rng.normal(0, 1, size=100)      # true slope 3, intercept 4

def train(lr, epochs=1000):
    w, b = 0.0, 0.0
    n = len(X)
    for _ in range(epochs):
        error = (w * X + b) - y
        grad_w = (2 / n) * np.dot(error, X)
        grad_b = (2 / n) * error.sum()
        w -= lr * grad_w
        b -= lr * grad_b
    mse = np.mean((w * X + b - y) ** 2)
    return w, b, mse

for lr in [0.0001, 0.01, 0.03]:
    w, b, mse = train(lr)
    print(f"lr={lr:<7} w={w:9.3g} b={b:9.3g} mse={mse:.3g}")
```
Output (NumPy 2.x):
```
lr=0.0001  w=     3.46 b=    0.646 mse=3.56
lr=0.01    w=     2.99 b=     3.96 mse=0.94
lr=0.03    w=-1.08e+147 b=-1.52e+146 mse=4.79e+295
```
- `0.0001`: too small. After 1000 steps the intercept is still far from 4.
- `0.01`: recovers the true line (w ≈ 3, b ≈ 4).
- `0.03`: too large for this unscaled feature; each step overshoots and the loss explodes.

## Takeaway
Gradient descent repeats "compute gradient, step downhill". Scale features, watch the loss
curve, and tune the learning rate on a log scale: it decides whether training crawls,
converges or diverges.
