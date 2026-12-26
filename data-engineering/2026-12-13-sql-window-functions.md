# SQL Window Functions for Analytics

**Date:** 2026-12-13 · **Category:** Data Engineering

## What it is
A **window function** computes a value for each row using a set of related rows
(the "window"), **without collapsing rows** the way `GROUP BY` does. You write
it as `function() OVER (PARTITION BY ... ORDER BY ...)`.

## Why it matters
Many everyday analytics questions need it:
- running totals and moving averages
- ranking ("top 3 products per category")
- comparing each row with the previous one (day-over-day change)
- removing duplicates by keeping the latest record per key

Without window functions you end up with self-joins and subqueries that are
slower and harder to read.

## Key points
- `PARTITION BY` splits rows into groups; the function restarts for each group.
- `ORDER BY` inside `OVER` sets the order within each group.
- Ranking: `ROW_NUMBER()` (1,2,3,4), `RANK()` (1,2,2,4), `DENSE_RANK()` (1,2,2,3).
- Offsets: `LAG(col)` looks at the previous row, `LEAD(col)` at the next.
- Aggregates as windows: `SUM`, `AVG`, `COUNT` with a frame such as
  `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` for a 3-row moving average.
- Window functions run after `WHERE`/`GROUP BY`, so to filter on them wrap the query in a CTE.
- Supported in PostgreSQL, MySQL 8+, SQL Server, BigQuery, Snowflake and SQLite (3.25+).

## Example (runs in SQLite via Python)
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE sales (day TEXT, region TEXT, amount INT);
INSERT INTO sales VALUES
 ('2026-12-10','south',100), ('2026-12-11','south',140), ('2026-12-12','south',90),
 ('2026-12-10','north',200), ('2026-12-11','north',180), ('2026-12-12','north',260);
""")
query = """
SELECT day, region, amount,
       SUM(amount) OVER (PARTITION BY region ORDER BY day)            AS running_total,
       amount - LAG(amount) OVER (PARTITION BY region ORDER BY day)   AS change_vs_prev,
       RANK() OVER (PARTITION BY day ORDER BY amount DESC)            AS rank_that_day
FROM sales
ORDER BY region, day;
"""
for row in db.execute(query):
    print(row)
# ('2026-12-10', 'north', 200, 200, None, 1)
# ('2026-12-11', 'north', 180, 380, -20, 1)
# ('2026-12-12', 'north', 260, 640, 80, 1)
# ('2026-12-10', 'south', 100, 100, None, 2)
# ('2026-12-11', 'south', 140, 240, 40, 2)
# ('2026-12-12', 'south', 90, 330, -50, 2)
```

**Dedup pattern** (keep the latest row per customer):
```sql
WITH ranked AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC) AS rn
  FROM customers_raw
)
SELECT * FROM ranked WHERE rn = 1;
```

## Takeaway
If a question sounds like "per group, compared with neighbours, in order", it is a
window function. Learn `ROW_NUMBER`, `LAG` and running `SUM` first; they cover most real cases.

## Further example: top-N per group with share of total
"Top 2 products by revenue in each category, and what percentage of the category each one makes up":
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE product_sales (category TEXT, product TEXT, revenue INT);
INSERT INTO product_sales VALUES
 ('books','sql guide',900), ('books','python basics',1200), ('books','ml intro',1200),
 ('books','git pocket',300), ('gadgets','usb hub',700), ('gadgets','webcam',1500),
 ('gadgets','headset',1100);
""")
query = """
WITH ranked AS (
  SELECT category, product, revenue,
         DENSE_RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS rnk,
         ROUND(100.0 * revenue / SUM(revenue) OVER (PARTITION BY category), 1) AS pct_of_category
  FROM product_sales
)
SELECT * FROM ranked WHERE rnk <= 2 ORDER BY category, rnk, product;
"""
for row in db.execute(query):
    print(row)
# ('books', 'ml intro', 1200, 1, 33.3)
# ('books', 'python basics', 1200, 1, 33.3)
# ('books', 'sql guide', 900, 2, 25.0)
# ('gadgets', 'webcam', 1500, 1, 45.5)
# ('gadgets', 'headset', 1100, 2, 33.3)
```
Two things to notice:
- `SUM(revenue) OVER (PARTITION BY category)` with no `ORDER BY` gives the **whole category total** on every row, which makes "share of total" a one-liner.
- The two books tied at 1200 both get rank 1 with `DENSE_RANK`, so "top 2 ranks" returns three books. Use `ROW_NUMBER()` instead if you need exactly two rows per group (and add a tie-breaker column to `ORDER BY` so the result is deterministic).
