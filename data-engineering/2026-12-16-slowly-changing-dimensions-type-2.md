# Slowly Changing Dimensions (SCD) Type 2

**Date:** 2026-12-16 · **Category:** Data Engineering

## What it is
In a data warehouse, **dimension tables** describe things like customers,
products or stores. Their attributes change slowly over time (a customer moves
city, a product changes category). **SCD** patterns decide how to record those
changes:

- **Type 0**: never change the value.
- **Type 1**: overwrite the old value (no history).
- **Type 2**: keep **every version as a new row** with validity dates.
- **Type 3**: keep only the previous value in an extra column.

## Why it matters
With Type 1, if a customer moves from Chennai to Bengaluru, all their past sales
suddenly look like Bengaluru sales, and last year's regional report changes.
Type 2 keeps history correct, so a sale is reported against the city the
customer lived in **at the time of the sale**.

## How Type 2 works
Each row carries:
- a **surrogate key** (`customer_sk`), unique per version, used by fact tables;
- the **business key** (`customer_id`) from the source system;
- `valid_from` / `valid_to` dates (open-ended rows use a far-future date);
- an `is_current` flag for easy filtering.

A daily load does two steps:
1. **Expire** the current row of every record whose tracked columns changed.
2. **Insert** a new current row for changed records and brand-new records.

Run in that order, the load is safe to re-run: on a second run nothing has
changed, so nothing is expired or inserted.

## Example (tested in SQLite; same idea in Postgres, Snowflake, BigQuery)
```sql
CREATE TABLE dim_customer (
    customer_sk   INTEGER PRIMARY KEY,
    customer_id   TEXT    NOT NULL,
    city          TEXT    NOT NULL,
    valid_from    DATE    NOT NULL,
    valid_to      DATE    NOT NULL DEFAULT '9999-12-31',
    is_current    INTEGER NOT NULL DEFAULT 1
);
INSERT INTO dim_customer (customer_id, city, valid_from)
VALUES ('C1', 'Chennai', '2026-01-01'), ('C2', 'Pune', '2026-01-01');

-- today's snapshot from the source system
CREATE TABLE stg_customer (customer_id TEXT, city TEXT);
INSERT INTO stg_customer VALUES ('C1', 'Bengaluru'), ('C2', 'Pune'), ('C3', 'Kochi');

-- Step 1: expire current rows whose tracked column changed
UPDATE dim_customer
SET valid_to = '2026-12-15', is_current = 0
WHERE is_current = 1
  AND EXISTS (SELECT 1 FROM stg_customer s
              WHERE s.customer_id = dim_customer.customer_id
                AND s.city <> dim_customer.city);

-- Step 2: insert new current rows for changed and new customers
INSERT INTO dim_customer (customer_id, city, valid_from)
SELECT s.customer_id, s.city, '2026-12-16'
FROM stg_customer s
LEFT JOIN dim_customer d
       ON d.customer_id = s.customer_id AND d.is_current = 1
WHERE d.customer_id IS NULL;
```
Result:
```
sk | id | city      | valid_from | valid_to   | current
 1 | C1 | Chennai   | 2026-01-01 | 2026-12-15 | 0
 3 | C1 | Bengaluru | 2026-12-16 | 9999-12-31 | 1
 2 | C2 | Pune      | 2026-01-01 | 9999-12-31 | 1
 4 | C3 | Kochi     | 2026-12-16 | 9999-12-31 | 1
```
To find the version valid on a sale date:
`... JOIN dim_customer d ON d.customer_id = f.customer_id AND f.sale_date BETWEEN d.valid_from AND d.valid_to`
(or store `customer_sk` in the fact table at load time). In dbt, **snapshots**
automate this pattern.

## Common mistakes
- **Inserting before expiring.** If step 2 runs first, the changed customer still has
  an old current row, the `LEFT JOIN` finds it, and the new version is never inserted.
  Keep the order expire → insert, ideally inside one transaction.
- **Overlapping or gapped validity ranges.** With `BETWEEN` (inclusive on both ends),
  the old row must end the day **before** the new one starts (`2026-12-15` /
  `2026-12-16` above). Ending both on the same day makes a sale on that date match two
  rows and double-counts it in joins.
- **Comparing columns that can be NULL with `<>`.** `NULL <> 'Pune'` is NULL, not true,
  so a change from or to NULL is silently missed. Use `IS DISTINCT FROM` (Postgres,
  Snowflake, BigQuery) or `IS NOT` in SQLite, or compare a hash of the tracked columns.
- **Joining facts on the business key without a date condition.** `ON d.customer_id =
  f.customer_id` alone matches every version, multiplying fact rows. Add the date
  range, or `is_current = 1` if you really want today's attributes.
- **Tracking every column.** Versioning on columns that change constantly (last login,
  loyalty points) makes the dimension grow huge. Only track columns whose history
  matters for reporting; treat the rest as Type 1.

## Takeaway
Use Type 1 when history doesn't matter, Type 2 when reports must reflect what was
true at the time. Expire-then-insert with surrogate keys and validity dates keeps
history accurate and the load re-runnable.
