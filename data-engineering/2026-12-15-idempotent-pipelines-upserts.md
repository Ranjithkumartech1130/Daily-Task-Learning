# Idempotent Data Pipelines with Upserts

**Date:** 2026-12-15 · **Category:** Data Engineering

## What it is
A pipeline step is **idempotent** if running it once or running it five times on
the same input leaves the target in the same state. The most common tool for this
is the **upsert**: insert a row if its key is new, otherwise update the existing row.

## Why it matters
Pipelines fail halfway and get retried, schedulers fire twice, and late data
arrives after you already loaded a day. If a load just does `INSERT`, every retry
creates duplicates and your revenue dashboard silently doubles. Idempotent steps
make retries and backfills safe and boring.

## Key points
- Every target table needs a clear **natural/business key** (e.g. `sale_date + store_id`),
  enforced with a primary key or unique constraint.
- Upsert syntax varies by database:
  - PostgreSQL / SQLite: `INSERT ... ON CONFLICT (key) DO UPDATE SET ...`
  - MySQL: `INSERT ... ON DUPLICATE KEY UPDATE ...`
  - Warehouses (BigQuery, Snowflake, Databricks): `MERGE INTO target USING source ON ...`
- Alternative pattern: **delete-then-insert a partition** (e.g. wipe `2026-12-14`
  and reload it) inside one transaction.
- Avoid non-deterministic logic in loads, such as `NOW()` as part of the key or
  random IDs, because a rerun then produces different rows.
- Process by **explicit date parameters** (`--date 2026-12-14`), not "yesterday
  relative to now", so a rerun next week loads the same data.

## Example: safe reloads with SQLite
```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("""
    CREATE TABLE daily_sales (
        sale_date TEXT,
        store_id  INTEGER,
        revenue   REAL,
        PRIMARY KEY (sale_date, store_id)
    )
""")

def load(rows):
    conn.executemany("""
        INSERT INTO daily_sales (sale_date, store_id, revenue)
        VALUES (?, ?, ?)
        ON CONFLICT (sale_date, store_id)
        DO UPDATE SET revenue = excluded.revenue
    """, rows)
    conn.commit()

batch = [("2026-12-14", 1, 1200.0), ("2026-12-14", 2, 850.5)]
load(batch)
load(batch)                          # retry after a crash: no duplicates
load([("2026-12-14", 2, 900.0)])     # late correction overwrites the value

print(list(conn.execute("SELECT * FROM daily_sales ORDER BY store_id")))
# [('2026-12-14', 1, 1200.0), ('2026-12-14', 2, 900.0)]
```
`excluded` refers to the row that was proposed for insertion.

## Takeaway
Design every load so it can be safely re-run: define a unique key, use upsert/MERGE
or partition overwrite, and drive runs by explicit dates. Then retries and backfills
stop being scary.

## Practice questions
1. A daily job runs `INSERT INTO daily_sales SELECT ... WHERE sale_date = CURRENT_DATE - 1`.
   It failed on Monday and was re-run on Wednesday. What two things go wrong?
2. Your upsert uses `ON CONFLICT (id)`, but the table has no primary key or unique
   constraint on `id`. What happens?
3. When would you choose "delete the partition, then insert" over a row-by-row upsert?
4. A load sets `loaded_at = NOW()` in every row and the dashboard compares row hashes
   to detect changes. Why does every rerun look like a change?

<details>
<summary>Answers</summary>

1. It loads Tuesday instead of Sunday (the date is relative to when it runs), and if
   Monday's run had partly succeeded, a plain `INSERT` adds duplicate rows. Pass the
   date explicitly and use an upsert or partition overwrite.
2. The database rejects it: PostgreSQL and SQLite need a unique index or constraint
   matching the conflict target. Without one there is nothing to "conflict" on.
3. When a whole slice (a day, a store) is recomputed together, especially if rows can
   disappear from the source. An upsert never removes rows that are gone; replacing
   the partition in one transaction does.
4. `NOW()` is different on every run, so the row content changes even though the
   business data didn't. Keep audit columns out of change detection, or set them only
   when the real values change.
</details>
