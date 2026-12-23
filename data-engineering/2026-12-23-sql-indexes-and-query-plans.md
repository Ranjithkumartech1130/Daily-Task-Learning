# SQL Indexes and Reading Query Plans

**Date:** 2026-12-23 · **Category:** Data Engineering

## What it is
An **index** is a separate, sorted data structure (usually a B-tree) that maps column
values to the rows that hold them, like the index at the back of a book. A **query plan**
is the database's step-by-step strategy for running a query; `EXPLAIN` shows it, so you
can see whether an index is used or the whole table is scanned.

## Why it matters
The same query can take seconds or microseconds depending on whether a suitable index
exists. Slow dashboards, API timeouts and expensive warehouse bills often trace back to a
full table scan on a filter or join column. Reading plans is how you find out *why* a
query is slow instead of guessing.

## How it works
- **Full scan vs. index lookup:** without an index, the database reads every row
  (`Seq Scan` in PostgreSQL, `SCAN` in SQLite). With one, it jumps straight to matching
  entries (`Index Scan`, `SEARCH ... USING INDEX`).
- **Composite indexes** follow the *leftmost-prefix rule*: an index on
  `(customer_id, status)` helps `WHERE customer_id = ?` and
  `WHERE customer_id = ? AND status = ?`, but not `WHERE status = ?` alone.
  Put equality-filtered columns first, range/sort columns after.
- **Covering index:** if the index contains every column the query needs, the table
  itself isn't touched at all ("index-only scan").
- **Selectivity:** an index on a column with few distinct values (e.g. a boolean) rarely
  helps; the planner may still choose a scan, and that can be the right call.
- Indexes aren't free: each `INSERT`/`UPDATE`/`DELETE` must update them, and they take
  disk space. Index what you filter, join and sort on, not every column.
- Wrapping the column in a function (`WHERE LOWER(email) = ...`) usually prevents index use
  unless you create an expression index on that same expression.
- `EXPLAIN` shows the estimated plan; PostgreSQL's `EXPLAIN ANALYZE` actually runs the
  query and shows real row counts and timings. Big gaps between estimated and actual rows
  often mean stale statistics (run `ANALYZE`).
- Analytical warehouses (BigQuery, Snowflake) rely more on partitioning and clustering
  than B-tree indexes, but the idea of reading less data is the same.

## Example
SQLite (bundled with Python), 500,000 orders:
```python
import random, sqlite3, time

con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, customer_id INT, status TEXT, total REAL)")
random.seed(0)
con.executemany(
    "INSERT INTO orders (customer_id, status, total) VALUES (?, ?, ?)",
    [(random.randint(1, 50_000), random.choice(["paid", "refunded", "pending"]),
      round(random.uniform(5, 500), 2)) for _ in range(500_000)],
)
query = "SELECT id, total FROM orders WHERE customer_id = ? AND status = 'paid'"

def plan_and_time(label):
    plan = con.execute("EXPLAIN QUERY PLAN " + query, (4242,)).fetchall()
    start = time.perf_counter()
    for _ in range(100):
        con.execute(query, (4242,)).fetchall()
    ms = (time.perf_counter() - start) * 1000 / 100
    print(f"{label}: {plan[0][3]}  (~{ms:.3f} ms/query)")

plan_and_time("before")
con.execute("CREATE INDEX idx_orders_customer_status ON orders (customer_id, status)")
plan_and_time("after ")
```
Output on my run (timings vary by machine):
```
before: SCAN orders  (~18.807 ms/query)
after : SEARCH orders USING INDEX idx_orders_customer_status (customer_id=? AND status=?)  (~0.007 ms/query)
```
The PostgreSQL equivalent to inspect a real query:
```sql
EXPLAIN ANALYZE
SELECT id, total FROM orders WHERE customer_id = 4242 AND status = 'paid';
```

## Takeaway
Before adding hardware, run `EXPLAIN`. If you see a full scan on a selective filter or
join column, a well-ordered (often composite) index is usually the fix, but every index
also slows writes, so add them for real query patterns.
