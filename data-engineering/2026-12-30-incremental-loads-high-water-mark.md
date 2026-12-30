# Incremental Loads with a High-Water Mark

**Date:** 2026-12-30 · **Category:** Data Engineering

## What it is
An **incremental load** copies only the rows that are new or changed since the last
run, instead of reloading the whole source table. The pipeline remembers how far it
got in a **high-water mark** (watermark): usually the largest `updated_at` timestamp
(or an increasing ID) it has already loaded.

Each run asks the source: *"give me everything with `updated_at` greater than my
watermark"*, loads it, then moves the watermark forward.

## Why it matters
- Full reloads of a 200-million-row table every hour are slow, expensive and put load
  on the production database.
- Incremental loads finish in seconds and can run often, so dashboards are fresher.
- Getting the watermark logic slightly wrong silently **drops or duplicates rows**,
  which is why it is worth learning the pitfalls.

## How it works / key points
1. **Store the watermark** in a small state table (or your orchestrator's state),
   one row per job.
2. **Extract** rows with `updated_at > watermark`, ordered by `updated_at`.
3. **Upsert** them into the target by primary key, so updated rows replace old
   versions and reruns don't create duplicates.
4. **Save the new watermark in the same transaction** as the data. If the load fails,
   neither moves.
- Use a column the source **always** updates on insert *and* update (a trigger or ORM
  default). A missing `updated_at` on one code path means lost changes.
- **Late commits**: a transaction that started at 10:00 but commits at 10:05 can carry
  a timestamp older than your watermark. A common fix is a **lookback window**
  (`updated_at > watermark - 10 minutes`); the upsert makes the overlap harmless.
- Keep timestamps in **UTC**. Mixing time zones creates gaps or overlaps.
- **Hard deletes are invisible** to this method. Use soft deletes (`deleted_at`),
  a periodic full compare, or Change Data Capture (CDC) from the database log.
- Plan for **backfills**: allow resetting the watermark to reload a range.

## Example: watermark + upsert with SQLite
```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE src_orders (id INTEGER PRIMARY KEY, amount REAL, updated_at TEXT);
CREATE TABLE dw_orders  (id INTEGER PRIMARY KEY, amount REAL, updated_at TEXT);
CREATE TABLE etl_state  (job TEXT PRIMARY KEY, watermark TEXT);
INSERT INTO etl_state VALUES ('orders', '1970-01-01 00:00:00');
""")

def run_incremental(job="orders"):
    (old_wm,) = db.execute("SELECT watermark FROM etl_state WHERE job = ?", (job,)).fetchone()
    rows = db.execute("""SELECT id, amount, updated_at FROM src_orders
                         WHERE updated_at > ? ORDER BY updated_at""", (old_wm,)).fetchall()
    with db:  # one transaction: data and watermark move together
        db.executemany("""INSERT INTO dw_orders VALUES (?, ?, ?)
                          ON CONFLICT (id) DO UPDATE SET
                            amount = excluded.amount, updated_at = excluded.updated_at""", rows)
        if rows:
            db.execute("UPDATE etl_state SET watermark = ? WHERE job = ?", (rows[-1][2], job))
    print(f"loaded {len(rows)} rows, watermark {old_wm} -> {rows[-1][2] if rows else old_wm}")

db.executemany("INSERT INTO src_orders VALUES (?, ?, ?)", [
    (1, 100.0, "2026-12-30 09:00:00"),
    (2, 250.0, "2026-12-30 09:05:00"),
])
run_incremental()   # loaded 2 rows, watermark 1970-01-01 00:00:00 -> 2026-12-30 09:05:00
run_incremental()   # loaded 0 rows, watermark 2026-12-30 09:05:00 -> 2026-12-30 09:05:00

db.execute("UPDATE src_orders SET amount = 120.0, updated_at = '2026-12-30 10:00:00' WHERE id = 1")
db.execute("INSERT INTO src_orders VALUES (3, 75.0, '2026-12-30 10:02:00')")
run_incremental()   # loaded 2 rows, watermark 2026-12-30 09:05:00 -> 2026-12-30 10:02:00

print(db.execute("SELECT * FROM dw_orders ORDER BY id").fetchall())
# [(1, 120.0, '2026-12-30 10:00:00'), (2, 250.0, '2026-12-30 09:05:00'),
#  (3, 75.0, '2026-12-30 10:02:00')]
```
The third run picks up both the updated order 1 and the new order 3, and the upsert
replaces the old amount instead of adding a duplicate row.

## Takeaway
Watermark + upsert + one transaction is the core of most incremental pipelines. Add a
small lookback window for late commits, keep everything in UTC, and remember that
deletes need soft-delete flags or CDC.
