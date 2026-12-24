# Feature Stores and Point-in-Time Correct Joins

**Date:** 2026-12-24 · **Category:** MLOps

## What it is
A **feature store** is a shared place to define, compute and serve ML features (like
"orders in the last 30 days"). It usually has two sides:
- an **offline store** with the full history of feature values, used to build training sets;
- an **online store** with only the latest value per entity, used for low-latency lookups
  at prediction time.

A **point-in-time join** builds training data by attaching, to each labelled event, the
feature value that was known *at that moment*, not the value known today.

## Why it matters
Joining on "latest value" leaks the future into training: the model sees information it
will never have when predicting live. Offline metrics look great, then production accuracy
drops. A feature store also stops every team from re-writing the same feature logic in
slightly different ways, which is a major cause of training-serving skew.

## Key points
- **Entity + timestamp.** Every feature row has an entity key (user_id) and an
  `updated_at` / event time. Every label row has the time the prediction would have been made.
- **As-of join.** For each label, pick the newest feature row with
  `updated_at <= event_at`. Never a later one.
- **Same definition, two stores.** The feature is defined once; a job writes it to the
  offline store and "materializes" the latest values to the online store.
- **Freshness / TTL.** Decide how old a value may be before it counts as missing.
- **Tools.** Open-source Feast and the feature stores built into the big cloud ML
  platforms follow this model. You can start with plain tables and `merge_asof`.

## Example
```python
import pandas as pd

# Feature values as they changed over time (offline store history)
features = pd.DataFrame({
    "user_id":    [1, 1, 1, 2, 2],
    "updated_at": pd.to_datetime(["2026-12-01", "2026-12-10", "2026-12-20",
                                  "2026-12-05", "2026-12-15"]),
    "orders_30d": [2, 5, 9, 1, 4],
})

# Labelled events we want to train on
events = pd.DataFrame({
    "user_id":  [1, 1, 2],
    "event_at": pd.to_datetime(["2026-12-12", "2026-12-21", "2026-12-06"]),
    "churned":  [0, 0, 1],
})

# Point-in-time join: latest feature row at or before event_at
train = pd.merge_asof(
    events.sort_values("event_at"),
    features.sort_values("updated_at"),
    left_on="event_at", right_on="updated_at",
    by="user_id", direction="backward",
)
print(train[["user_id", "event_at", "orders_30d", "churned"]])
```
Output:
```
   user_id   event_at  orders_30d  churned
0        2 2026-12-06           1        1
1        1 2026-12-12           5        0
2        1 2026-12-21           9        0
```
A naive join on the latest value would give user 1 on 12 Dec `orders_30d = 9` and user 2
`orders_30d = 4`. Both numbers come from *after* the event, which is leakage.

## Takeaway
Store feature history with timestamps and build training sets with as-of joins. Serve the
same feature definition from an online store so training and production see the same data.
