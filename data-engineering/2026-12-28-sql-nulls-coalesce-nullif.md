# NULLs in SQL: Three-Valued Logic, COALESCE and NULLIF

**Date:** 2026-12-28 · **Category:** Data Engineering

## What it is
In SQL, `NULL` means **"unknown / missing"**, not zero and not an empty string. Because
the value is unknown, comparisons with it are also unknown. SQL therefore uses
**three-valued logic**: a condition can be `TRUE`, `FALSE` or `UNKNOWN`, and a `WHERE`
clause keeps only the rows where it is `TRUE`.

## Why it matters
- NULLs silently change query results: rows vanish from filters, averages shift,
  counts don't match. Nothing errors, so these bugs reach dashboards.
- Joins on nullable keys, `NOT IN` subqueries and `<>` filters are the usual suspects.
- Clean pipelines decide up front what NULL means for each column and handle it once.

## Key points
- `x = NULL` and `x <> NULL` are never TRUE. Use `IS NULL` / `IS NOT NULL`.
- `col <> 'A'` also **drops the NULL rows**, because `NULL <> 'A'` is UNKNOWN.
  For a null-safe comparison use `IS DISTINCT FROM` (PostgreSQL, SQLite 3.39+, and
  others) or add `OR col IS NULL`.
- Aggregates **skip NULLs**: `COUNT(col)`, `SUM`, `AVG`, `MIN`, `MAX`. Only `COUNT(*)`
  counts every row. `AVG(discount)` is "average of known discounts", not "average per order".
- `COALESCE(a, b, c)` returns the first non-NULL argument: great for defaults.
- `NULLIF(a, b)` returns NULL when `a = b`: handy for turning `''` into NULL or for
  avoiding divide-by-zero with `x / NULLIF(y, 0)`.
- `NOT IN (subquery)` returns no rows if the subquery contains a NULL. Prefer
  `NOT EXISTS` (see the semi-joins and anti-joins note).
- In `GROUP BY`, all NULLs fall into one group; sort order of NULLs differs by database.

## Example: the traps on a tiny table (SQLite via Python)
```python
import sqlite3
con = sqlite3.connect(":memory:")
con.executescript("""
CREATE TABLE orders (id INTEGER, customer TEXT, discount REAL, coupon TEXT);
INSERT INTO orders VALUES
  (1, 'asha',  10.0, 'NEWYEAR'),
  (2, 'ravi',  NULL, NULL),
  (3, 'meena', 0.0,  ''),
  (4, NULL,    5.0,  'NEWYEAR');
""")
q = {
 "count(*) vs count(col)": "SELECT COUNT(*), COUNT(discount), COUNT(customer) FROM orders",
 "AVG ignores NULL":       "SELECT AVG(discount), AVG(COALESCE(discount, 0)) FROM orders",
 "= NULL finds nothing":   "SELECT COUNT(*) FROM orders WHERE coupon = NULL",
 "IS NULL works":          "SELECT COUNT(*) FROM orders WHERE coupon IS NULL",
 "<> drops NULL rows":     "SELECT id FROM orders WHERE coupon <> 'NEWYEAR'",
 "NULLIF empty -> NULL":   "SELECT id, COALESCE(NULLIF(coupon, ''), 'none') FROM orders",
 "NOT IN with NULL":       "SELECT COUNT(*) FROM orders WHERE id NOT IN (1, NULL)",
}
for name, sql in q.items():
    print(f"{name:24} {con.execute(sql).fetchall()}")
```
Output:
```
count(*) vs count(col)   [(4, 3, 3)]
AVG ignores NULL         [(5.0, 3.75)]
= NULL finds nothing     [(0,)]
IS NULL works            [(1,)]
<> drops NULL rows       [(3,)]          <- order 2 (coupon NULL) is missing
NULLIF empty -> NULL     [(1, 'NEWYEAR'), (2, 'none'), (3, 'none'), (4, 'NEWYEAR')]
NOT IN with NULL         [(0,)]          <- one NULL in the list empties the result
```
Note the two different averages: 5.0 (over the three known discounts) vs 3.75 (treating
missing as 0). Which one is right is a business decision, not a SQL one.

## Takeaway
Treat NULL as "unknown" and expect it to make conditions unknown too. Use `IS NULL`,
`IS DISTINCT FROM`, `COALESCE` and `NULLIF` deliberately, prefer `NOT EXISTS` over
`NOT IN`, and write down what NULL means for every important column.
