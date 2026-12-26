# Semi-Joins and Anti-Joins: EXISTS, NOT EXISTS and the NOT IN Trap

**Date:** 2026-12-26 · **Category:** Data Engineering

## What it is
- A **semi-join** returns rows from table A that have **at least one** match in table B,
  without returning B's columns and without duplicating A's rows.
  ("Customers who have placed an order.")
- An **anti-join** returns rows from A that have **no** match in B.
  ("Customers who have never ordered", "events with no matching user".)

SQL has no `SEMI JOIN` keyword in most databases; you write them with `EXISTS`,
`NOT EXISTS`, `IN`, `NOT IN` or a `LEFT JOIN ... IS NULL`.

## Why it matters
- These questions come up constantly: finding orphan records in data-quality checks,
  inactive users for re-engagement, rows not yet loaded in an incremental pipeline.
- Using a plain `JOIN` for "has any order" silently **duplicates** rows when there are
  several matches, which then inflates sums and counts.
- `NOT IN` has a nasty NULL behaviour that can return **zero rows** with no error.

## Key points
- `EXISTS (SELECT 1 FROM b WHERE b.key = a.key)` stops at the first match per row and
  never duplicates A's rows.
- `NOT EXISTS` is the safest anti-join: it handles NULLs the way you expect.
- `LEFT JOIN b ... WHERE b.<non-null column> IS NULL` is an equivalent anti-join; check a
  column that can never be NULL in a real match, such as B's primary key.
- **The NOT IN trap:** `x NOT IN (1, 2, NULL)` means `x <> 1 AND x <> 2 AND x <> NULL`.
  Comparing with NULL gives UNKNOWN, so the whole condition is never TRUE and **no rows
  come back**. One NULL in the subquery is enough.
- Most modern query planners turn `EXISTS`/`NOT EXISTS` into efficient hash or merge
  joins; an index on the join key in B helps when B is large.

## Example (SQLite via Python)
```python
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE customers (id INT, name TEXT);
CREATE TABLE orders (id INT, customer_id INT, amount INT);
INSERT INTO customers VALUES (1,'Asha'), (2,'Ravi'), (3,'Meena'), (4,'Karthik');
INSERT INTO orders VALUES (10,1,500), (11,1,250), (12,3,900), (13,NULL,120);  -- guest order
""")

def show(label, sql):
    print(f"{label:<22}", [r[0] for r in db.execute(sql)])

show("EXISTS (semi):", """SELECT name FROM customers c
  WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)""")
show("plain JOIN (dupes):", """SELECT c.name FROM customers c
  JOIN orders o ON o.customer_id = c.id""")
show("NOT EXISTS (anti):", """SELECT name FROM customers c
  WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)""")
show("LEFT JOIN IS NULL:", """SELECT c.name FROM customers c
  LEFT JOIN orders o ON o.customer_id = c.id WHERE o.id IS NULL""")
show("NOT IN (trap!):", """SELECT name FROM customers
  WHERE id NOT IN (SELECT customer_id FROM orders)""")
show("NOT IN, NULLs removed:", """SELECT name FROM customers
  WHERE id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL)""")
```
Output:
```
EXISTS (semi):         ['Asha', 'Meena']
plain JOIN (dupes):    ['Asha', 'Asha', 'Meena']
NOT EXISTS (anti):     ['Ravi', 'Karthik']
LEFT JOIN IS NULL:     ['Ravi', 'Karthik']
NOT IN (trap!):        []
NOT IN, NULLs removed: ['Ravi', 'Karthik']
```
The single guest order with `customer_id = NULL` is enough to make the plain `NOT IN`
return nothing.

## Takeaway
For "has a match" use `EXISTS`; for "has no match" use `NOT EXISTS`. Avoid `NOT IN` with a
subquery unless the column is declared `NOT NULL`.
