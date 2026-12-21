# Star Schema: Fact and Dimension Tables

**Date:** 2026-12-21 · **Category:** Data Engineering

## What it is
A **star schema** is the classic way to model data for analytics. One central
**fact table** holds measurable events (sales, clicks, payments), and it is surrounded by
**dimension tables** that describe the context of each event (date, product, customer,
store). Drawn out, the fact table is the centre and the dimensions are the points of a star.

## Why it matters
Operational databases are normalized for fast, safe writes, which makes reporting queries
long and slow. A star schema is shaped for reading: queries become "join the facts to a few
dimensions, filter, group by". BI tools (Power BI, Looker, Tableau) and dbt projects are
built around this model, so it is one of the first things a data engineer is expected to know.

## Key points
- **Declare the grain first**: what does one fact row mean? e.g. "one product sold in one
  store on one day". Mixing grains in one table causes double counting.
- **Facts** are numeric and additive where possible (units, revenue). Store foreign keys to
  dimensions, not descriptive text.
- **Dimensions** are wide and descriptive (product name, category, brand, city, region).
  They are what you filter and group by.
- Use **surrogate keys** (simple integers) in dimensions, not source-system IDs, so you can
  track history (see SCD Type 2) and combine sources.
- A **date dimension** with columns like month, quarter, weekday and holiday flags saves a
  lot of repeated date logic.
- **Star vs. snowflake:** a snowflake schema normalizes dimensions further (product →
  category table). It saves a little space but adds joins; star is usually preferred.
- In dbt-style projects these are often called `fct_` and `dim_` models.

## Example
```python
import sqlite3

con = sqlite3.connect(":memory:")
con.executescript("""
CREATE TABLE dim_date    (date_key INTEGER PRIMARY KEY, full_date TEXT, month TEXT, is_weekend INTEGER);
CREATE TABLE dim_product (product_key INTEGER PRIMARY KEY, name TEXT, category TEXT);
CREATE TABLE dim_store   (store_key INTEGER PRIMARY KEY, city TEXT, region TEXT);

-- grain: one row per product per store per day
CREATE TABLE fact_sales (
    date_key    INTEGER REFERENCES dim_date(date_key),
    product_key INTEGER REFERENCES dim_product(product_key),
    store_key   INTEGER REFERENCES dim_store(store_key),
    units       INTEGER,
    revenue     REAL
);

INSERT INTO dim_date VALUES
  (20261219, '2026-12-19', '2026-12', 1),
  (20261220, '2026-12-20', '2026-12', 1),
  (20261221, '2026-12-21', '2026-12', 0);
INSERT INTO dim_product VALUES
  (1, 'Notebook', 'Stationery'), (2, 'Pen pack', 'Stationery'), (3, 'Headphones', 'Electronics');
INSERT INTO dim_store VALUES
  (1, 'Chennai', 'South'), (2, 'Bengaluru', 'South'), (3, 'Delhi', 'North');
INSERT INTO fact_sales VALUES
  (20261219, 1, 1, 10, 500),  (20261219, 3, 3, 2, 3000),
  (20261220, 2, 2, 25, 750),  (20261220, 3, 1, 1, 1500),
  (20261221, 1, 3, 8, 400),   (20261221, 2, 1, 12, 360);
""")

query = """
SELECT s.region, p.category, SUM(f.units) AS units, SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_date d    ON f.date_key = d.date_key
JOIN dim_product p ON f.product_key = p.product_key
JOIN dim_store s   ON f.store_key = s.store_key
WHERE d.is_weekend = 1
GROUP BY s.region, p.category
ORDER BY revenue DESC;
"""
for row in con.execute(query):
    print(row)
```
Output — weekend revenue by region and category:
```
('North', 'Electronics', 2, 3000.0)
('South', 'Electronics', 1, 1500.0)
('South', 'Stationery', 35, 1250.0)
```

## Takeaway
Pick the grain, put measurements in a fact table and descriptions in dimension tables.
Almost every business question then becomes the same simple join-filter-group query.
