# Surrogate Keys vs. Natural Keys

**Date:** 2027-01-02 · **Category:** Data Engineering

## What it is
- A **natural key** (business key) is an identifier that already means something
  in the real world or the source system: an email, a PAN number, an order
  number, a product SKU, a customer ID from the CRM.
- A **surrogate key** is a meaningless ID the database or warehouse creates
  itself, usually an auto-increment integer or a UUID, used only to join tables.

## Why it matters
Natural keys look convenient, but they cause trouble when they:
- **change** (people change email addresses, SKUs get renamed),
- **collide** across sources (two systems both use customer `C001`),
- **get reused** (a deleted username is taken by someone new), or
- are **long strings**, which make joins and indexes on big fact tables slower.

In a warehouse, surrogate keys also make history possible: with SCD Type 2 one
customer has several dimension rows, and each version needs its own key.

## Key points
- Use a **surrogate key as the primary key** of dimension tables and as the
  foreign key in fact tables.
- **Keep the natural key as a column** with a unique constraint (per source and,
  for SCD2, per current row), so you can look rows up and detect duplicates.
- Include the **source system** in the natural key when several systems feed one
  table.
- Integers are compact and fast to join; UUIDs or hash keys (e.g. a hash of
  source + natural key) can be generated in parallel without a central counter.
- Never expose warehouse surrogate keys to users or other systems as business IDs.
- During fact loads, **look up** the surrogate key from the natural key; send
  unmatched rows to an "unknown member" row or a quarantine table instead of
  dropping them silently.

## Example (SQLite)
```sql
CREATE TABLE dim_customer (
    customer_sk   INTEGER PRIMARY KEY,          -- surrogate key (warehouse-owned)
    source_system TEXT NOT NULL,                -- where the natural key comes from
    customer_id   TEXT NOT NULL,                -- natural/business key
    email         TEXT,
    city          TEXT,
    UNIQUE (source_system, customer_id)         -- natural key stays unique
);

CREATE TABLE fact_orders (
    order_id    TEXT PRIMARY KEY,
    customer_sk INTEGER NOT NULL REFERENCES dim_customer(customer_sk),
    amount      REAL NOT NULL
);

-- Two source systems both use "C001" for DIFFERENT people
INSERT INTO dim_customer (source_system, customer_id, email, city) VALUES
    ('shop',   'C001', 'asha@example.com', 'Chennai'),
    ('mobile', 'C001', 'ravi@example.com', 'Madurai'),
    ('shop',   'C002', 'meena@example.com', 'Coimbatore');

-- Loading facts: look up the surrogate key from the natural key
INSERT INTO fact_orders (order_id, customer_sk, amount)
SELECT 'O-1', customer_sk, 499.0 FROM dim_customer
WHERE source_system = 'shop' AND customer_id = 'C001';
INSERT INTO fact_orders (order_id, customer_sk, amount)
SELECT 'O-2', customer_sk, 250.0 FROM dim_customer
WHERE source_system = 'mobile' AND customer_id = 'C001';

-- The customer changes email: no fact row needs to change
UPDATE dim_customer SET email = 'asha.k@example.com'
WHERE source_system = 'shop' AND customer_id = 'C001';

SELECT d.source_system, d.customer_id, d.email, f.order_id, f.amount
FROM fact_orders f JOIN dim_customer d USING (customer_sk)
ORDER BY f.order_id;
```
Result:
```
shop   | C001 | asha.k@example.com | O-1 | 499.0
mobile | C001 | ravi@example.com   | O-2 | 250.0
```
Both "C001" customers stay separate, and the email change touched one dimension
row instead of every order. (For SCD Type 2 you would relax the unique constraint
to "one *current* row per natural key".)

## Takeaway
Join on small, meaningless surrogate keys; keep the natural key (plus its source)
as a unique, searchable column. Identifiers from the business can change, collide
or be reused, so don't make them the backbone of your joins.
