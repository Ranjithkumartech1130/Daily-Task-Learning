# Detecting Data Drift in Production Models

**Date:** 2026-12-13 · **Category:** MLOps

## What it is
**Data drift** happens when the inputs a model sees in production stop looking like
the data it was trained on. **Concept drift** happens when the relationship between
inputs and the target changes, so the same input should now get a different answer.

## Why it matters
Models rarely fail loudly. Accuracy quietly decays while the API still returns 200 OK.
Drift monitoring is often the first warning you get, especially when true labels arrive late.

## Common detection methods
| Method | Good for | Rule of thumb |
|---|---|---|
| **PSI** (Population Stability Index) | Binned numeric/categorical features | < 0.1 stable · 0.1–0.25 watch · > 0.25 drift |
| **Kolmogorov–Smirnov test** | Continuous features | p < 0.05 → distributions differ |
| **Chi-square test** | Categorical features | p < 0.05 → distributions differ |
| **Prediction drift** | When labels are delayed | Watch the distribution of model outputs |

## Example: PSI in NumPy
```python
import numpy as np

def psi(expected, actual, bins=10):
    edges = np.quantile(expected, np.linspace(0, 1, bins + 1))
    edges[0], edges[-1] = -np.inf, np.inf
    e = np.histogram(expected, edges)[0] / len(expected)
    a = np.histogram(actual, edges)[0] / len(actual)
    e, a = np.clip(e, 1e-6, None), np.clip(a, 1e-6, None)
    return float(np.sum((a - e) * np.log(a / e)))

train_ages = np.random.normal(35, 8, 10_000)
prod_ages  = np.random.normal(41, 9, 2_000)   # users got older
print(f"PSI = {psi(train_ages, prod_ages):.3f}")  # well above 0.25 → drift
```

## A practical monitoring loop
1. Save a **reference snapshot** of the training features.
2. Every day or week, compute drift per feature against that snapshot.
3. Alert on the features that matter most to the model (check feature importance).
4. When drift is confirmed: check for upstream bugs first, *then* consider retraining.

Open-source tools such as Evidently and NannyML ship these checks as ready-made reports.

## Takeaway
Drift is not automatically a reason to retrain. Often it's a broken pipeline. Investigate before you retrain.
