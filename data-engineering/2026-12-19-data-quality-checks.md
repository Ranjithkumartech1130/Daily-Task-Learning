# Data Quality Checks in Pipelines

**Date:** 2026-12-19 · **Category:** Data Engineering

## What it is
Data quality checks are automatic tests that run on data (not code) as it moves
through a pipeline. They answer questions like "is the key column unique?", "are
required fields filled?", "are values in a valid range?" and "did today's data
actually arrive?". If a check fails, the pipeline stops or raises an alert before
bad data reaches dashboards or models.

## Why it matters
Pipelines often "succeed" while producing wrong data: an upstream team renames a
column, a source sends duplicates, a currency field switches from rupees to paise.
Nobody notices until a report looks odd days later. Checks catch these problems at
the boundary, where they are cheap to fix.

## Key points
Common check types (most tools offer these under similar names):
- **Schema**: expected columns and types exist.
- **Not null**: required columns have no missing values.
- **Uniqueness**: primary keys appear once.
- **Accepted values / range**: `status` is one of a known set; `amount >= 0`.
- **Referential integrity**: every `customer_id` in orders exists in customers.
- **Volume**: row count is within a normal band (a sudden 90% drop is suspicious).
- **Freshness**: the newest timestamp is recent enough.

Good practice:
- Run checks right after loading raw data and again before publishing results.
- Split into **blocking** checks (stop the pipeline) and **warning** checks (alert only).
- Store failing rows somewhere you can inspect, not just a pass/fail flag.
- Tools such as dbt tests, Great Expectations and Soda do this at scale; the ideas
  are the same as the hand-written version below.

## Example: simple checks with pandas
```python
import pandas as pd

orders = pd.DataFrame({
    "order_id": [101, 102, 102, 104, 105],
    "customer_id": [1, 2, 2, 9, 3],
    "amount": [499.0, 1200.0, 1200.0, -50.0, None],
    "status": ["paid", "paid", "paid", "refunded", "shipped?"],
    "created_at": pd.to_datetime(["2026-12-18 09:00", "2026-12-18 10:30",
                                  "2026-12-18 10:30", "2026-12-18 11:00",
                                  "2026-12-18 12:15"]),
})
customers = pd.DataFrame({"customer_id": [1, 2, 3]})

checks = {
    "order_id is unique":        ~orders["order_id"].duplicated(keep=False),
    "amount is not null":        orders["amount"].notna(),
    "amount >= 0":               orders["amount"].fillna(0) >= 0,
    "status in accepted values": orders["status"].isin({"paid", "shipped", "refunded"}),
    "customer exists":           orders["customer_id"].isin(customers["customer_id"]),
}

failed = False
for name, ok in checks.items():
    bad = orders.loc[~ok, "order_id"].tolist()
    print(f"{'PASS' if not bad else 'FAIL'}  {name}" + (f"  -> order_ids {bad}" if bad else ""))
    failed |= bool(bad)

now = pd.Timestamp("2026-12-19 06:00")
age_hours = (now - orders["created_at"].max()) / pd.Timedelta(hours=1)
print(f"{'PASS' if age_hours <= 24 else 'FAIL'}  freshness: newest row is {age_hours:.1f}h old")

if failed:
    print("Blocking checks failed: stop the pipeline and inspect the rows above.")
```
Output: every row-level check fails and names the bad `order_id`s
(e.g. `FAIL  order_id is unique  -> order_ids [102, 102]`), freshness passes at
17.8h, and the last line tells the pipeline to stop.

## Takeaway
Test your data like you test your code. Start with a handful of checks (unique key,
not-null, valid values, row count, freshness) on your most important tables, make
the critical ones block the pipeline, and keep the failing rows for debugging.
