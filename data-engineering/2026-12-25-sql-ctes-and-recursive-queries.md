# SQL CTEs and Recursive Queries

**Date:** 2026-12-25 · **Category:** Data Engineering

## What it is
A **CTE** (Common Table Expression) is a named, temporary result set defined with `WITH`
at the top of a query. You can then select from it like a table. A **recursive CTE**
(`WITH RECURSIVE`) refers to itself, which lets SQL walk hierarchies and graphs: org
charts, category trees, bill-of-materials, folder structures.

## Why it matters
- **Readability:** a 60-line query with three nested subqueries becomes a few named
  steps read top to bottom, which is how most dbt models and warehouse SQL are written.
- **Reuse within a query:** define a filtered set once and join to it several times.
- **Hierarchies without application loops:** one recursive query replaces N round trips
  from Python ("get children, then their children, then…").
- Supported in PostgreSQL, MySQL 8+, SQLite, SQL Server, BigQuery, Snowflake and others
  (syntax details vary slightly, e.g. SQL Server omits the `RECURSIVE` keyword).

## How it works
- Plain CTE: `WITH name AS (SELECT ...) SELECT ... FROM name`. Chain several with commas:
  `WITH a AS (...), b AS (SELECT ... FROM a) SELECT ... FROM b`.
- Recursive CTE has two parts joined by `UNION ALL`:
  1. **Anchor member:** the starting rows (e.g. the CEO, the root category).
  2. **Recursive member:** joins the table to the CTE itself to find the next level.
  The engine repeats step 2 using only the rows produced in the previous round, and stops
  when a round produces no new rows.
- **Guard against cycles:** if the data has a loop (A manages B, B manages A), recursion
  never ends. Add a depth limit (`WHERE depth < 20`), track the visited path, or use
  `UNION` instead of `UNION ALL` to drop repeated rows.
- CTEs are mainly a readability tool; whether the database materialises them or inlines
  them into the main query depends on the engine, so check the query plan if performance matters.

## Example
Runnable with Python's built-in `sqlite3`:
```python
import sqlite3

con = sqlite3.connect(":memory:")
con.executescript("""
CREATE TABLE employees (id INTEGER PRIMARY KEY, name TEXT, manager_id INTEGER, salary INTEGER);
INSERT INTO employees VALUES
  (1, 'Asha', NULL, 300), (2, 'Bala', 1, 200), (3, 'Chitra', 1, 210),
  (4, 'Dev', 2, 120),     (5, 'Esha', 2, 110), (6, 'Farid', 4, 90);
""")

# 1) Plain CTE: name an intermediate result, then use it
team_totals = """
WITH team AS (
    SELECT manager_id, COUNT(*) AS reports, SUM(salary) AS payroll
    FROM employees WHERE manager_id IS NOT NULL GROUP BY manager_id
)
SELECT e.name, t.reports, t.payroll
FROM team t JOIN employees e ON e.id = t.manager_id
ORDER BY t.payroll DESC;
"""
for row in con.execute(team_totals):
    print(row)

# 2) Recursive CTE: walk the reporting chain from the CEO down
org_chart = """
WITH RECURSIVE chain(id, name, depth, path) AS (
    SELECT id, name, 0, name FROM employees WHERE manager_id IS NULL   -- anchor
    UNION ALL
    SELECT e.id, e.name, c.depth + 1, c.path || ' > ' || e.name        -- recursive step
    FROM employees e JOIN chain c ON e.manager_id = c.id
)
SELECT depth, path FROM chain ORDER BY path;
"""
for depth, path in con.execute(org_chart):
    print(depth, path)
```
Output:
```
('Asha', 2, 410)
('Bala', 2, 230)
('Dev', 1, 90)
0 Asha
1 Asha > Bala
2 Asha > Bala > Dev
3 Asha > Bala > Dev > Farid
2 Asha > Bala > Esha
1 Asha > Chitra
```

## Takeaway
Use CTEs to break complex SQL into named, readable steps. Use `WITH RECURSIVE`
(anchor + recursive step + `UNION ALL`) for trees and hierarchies, and always guard
against cycles with a depth limit or path check.
