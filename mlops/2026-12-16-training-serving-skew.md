# Training–Serving Skew and How to Prevent It

**Date:** 2026-12-16 · **Category:** MLOps

## What it is
**Training–serving skew** is when the data a model sees in production is
processed differently from the data it was trained on. The model is fine, but
its inputs are subtly wrong, so predictions get worse without any error message.

It is different from data drift: drift means the real world changed; skew means
*your own code* produces different features in two places.

## Why it matters
- Offline metrics look great, live performance is poor, and nothing crashes.
- It is very common when a data scientist writes features in a notebook (pandas)
  and an engineer re-implements them in the API (Java, Go, SQL…).
- Small differences add up: a different default for missing values, a log vs no
  log, a time zone mismatch, or normalisation stats recomputed on live data.

## Common causes
- **Duplicated feature logic** in two code bases that slowly diverge.
- **Different statistics**: mean/std or vocabulary recomputed at serving time
  instead of reusing the ones from training.
- **Missing-value handling**: `NaN` in training, `0` or `""` from the API.
- **Time leakage**: training used values that were only known later
  (for example, a "total orders this month" computed at month end).
- **Unit or format changes**: rupees vs paise, seconds vs milliseconds, UTC vs IST.

## How to prevent it
1. Put feature code in **one shared function or package** used by both the
   training pipeline and the serving service.
2. **Save preprocessing artifacts** (scalers, encoders, vocabularies) with the
   model version and load them at serving time. A scikit-learn `Pipeline` that
   includes the preprocessing steps does this naturally.
3. **Log the features actually used at serving time**, then compare their
   distributions with the training set on a schedule.
4. Add a **parity test** in CI: feed the same raw records through both paths and
   assert the feature vectors match.
5. For larger teams, a **feature store** gives one definition for offline
   (training) and online (serving) features.

## Example: one feature function plus saved stats
```python
import json
import math

# --- features.py: ONE function used by both training and serving ---
def build_features(raw: dict, stats: dict) -> list[float]:
    amount = float(raw.get("amount") or 0.0)
    z_amount = (amount - stats["amount_mean"]) / stats["amount_std"]
    log_amount = math.log1p(max(amount, 0.0))
    is_weekend = 1.0 if raw["day_of_week"] in ("Sat", "Sun") else 0.0
    return [z_amount, log_amount, is_weekend]

# --- training: compute stats ONCE and save them with the model ---
train_rows = [
    {"amount": 120.0, "day_of_week": "Mon"},
    {"amount": 80.0, "day_of_week": "Sat"},
    {"amount": 200.0, "day_of_week": "Wed"},
]
amounts = [r["amount"] for r in train_rows]
mean = sum(amounts) / len(amounts)
std = (sum((a - mean) ** 2 for a in amounts) / len(amounts)) ** 0.5
with open("feature_stats.json", "w") as f:
    json.dump({"amount_mean": mean, "amount_std": std}, f)
X_train = [build_features(r, {"amount_mean": mean, "amount_std": std}) for r in train_rows]

# --- serving: load the SAME stats and call the SAME function ---
with open("feature_stats.json") as f:
    serving_stats = json.load(f)
x_live = build_features({"amount": 120.0, "day_of_week": "Mon"}, serving_stats)

assert x_live == X_train[0], "training/serving skew detected!"   # parity test
```

## Practice questions
1. Offline AUC is 0.91, but a week after launch the live AUC is 0.78. The input
   data looks the same as last year's. Is this more likely drift or skew, and what
   would you check first?
2. Why is recomputing the mean and standard deviation on live traffic at serving
   time a source of skew, even though the formula is the same?
3. In the training data, a missing `amount` was stored as `NaN` and imputed with
   the median. The API sends `0` when the field is empty. What goes wrong?
4. What does a parity test compare, and where should it run?

<details>
<summary>Answers</summary>

1. Skew is more likely: the world didn't change, but the model's live inputs may
   be built differently. Log the features the service actually sends to the model
   and compare them, column by column, with the training features for the same
   records.
2. The live statistics describe a different (often small or shifting) sample, so
   the same raw value maps to a different scaled value than it did in training.
   The model learned weights for the training scaling, so its inputs are now off.
3. The model learned that "missing" looks like the median amount. In production,
   missing values arrive as a real `0`, a very different value, so those rows get
   systematically wrong predictions and nothing raises an error.
4. It feeds the same raw records through the training feature code and the serving
   feature code and asserts the resulting feature vectors are identical. It should
   run in CI on every change to either path, using a fixed sample of real records.
</details>

## Takeaway
Write feature logic once, ship the fitted preprocessing with the model, and test
that training and serving produce identical vectors for the same input.
