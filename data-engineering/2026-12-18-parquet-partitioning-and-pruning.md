# Partitioning Parquet Data and Partition Pruning

**Date:** 2026-12-18 · **Category:** Data Engineering

## What it is
**Partitioning** splits a big dataset into folders based on the value of one or more
columns. The common "Hive-style" layout puts the column name and value in the path:
```
events/event_date=2026-12-18/country=IN/part-0.parquet
```
**Partition pruning** is what the query engine does with this layout: if a query filters on
a partition column, it skips every folder that can't match without opening its files.

## Why it matters
Data lakes are billed and timed by how much data you scan. A query for "yesterday in India"
over a year of data can read one folder instead of thousands of files. Spark, Hive, Trino,
Athena, BigQuery external tables, DuckDB, pandas and PyArrow all understand this layout.

## Key points
- **Pick columns you filter on all the time**, usually a date (`event_date`) and maybe one
  low-cardinality column (`country`, `region`).
- **Avoid high-cardinality partitions** like `user_id`. You get millions of tiny files, and
  listing and opening them becomes the bottleneck ("small files problem").
- Aim for files in the roughly hundreds-of-MB range rather than many KB-sized ones.
  Compact small files with a periodic job.
- The filter must be on the **partition column itself**. Filtering on `timestamp` when you
  partitioned by `event_date` may not prune; add the `event_date` filter too.
- Inside each Parquet file, row-group statistics (min/max) give a second level of skipping
  for non-partition columns.
- Table formats like Iceberg, Delta Lake and Hudi track partitions and files in metadata,
  which avoids slow folder listings and makes changes safer.

## Example: write and read partitions with pandas + PyArrow
```python
import numpy as np
import pandas as pd
import pyarrow.dataset as ds

rng = np.random.default_rng(0)
df = pd.DataFrame({
    "event_date": np.repeat(["2026-12-16", "2026-12-17", "2026-12-18"], 4),
    "country": ["IN", "US"] * 6,
    "user_id": rng.integers(1, 100, 12),
    "amount": rng.integers(100, 1000, 12),
})

# Writes lake/events/event_date=.../country=.../<file>.parquet  (6 folders)
df.to_parquet("lake/events", partition_cols=["event_date", "country"], index=False)

# Read only one day + one country
dataset = ds.dataset("lake/events", format="parquet", partitioning="hive")
expr = (ds.field("event_date") == "2026-12-18") & (ds.field("country") == "IN")
frags = list(dataset.get_fragments(filter=expr))
print(len(dataset.files), "files total,", len(frags), "file(s) scanned")
print(dataset.to_table(filter=expr).to_pandas())

# The same filter in pandas
subset = pd.read_parquet("lake/events",
                         filters=[("event_date", "=", "2026-12-18"), ("country", "=", "IN")])
```
Output on my run (pandas 3.0, PyArrow 26):
```
6 files total, 1 file(s) scanned
   user_id  amount  event_date country
0       18     349  2026-12-18      IN
1       65     703  2026-12-18      IN
```
The partition values come back as columns even though they are not stored inside the files.

The SQL version in Spark or Athena is just `WHERE event_date = '2026-12-18' AND country = 'IN'`.

## Takeaway
Partition by the columns your queries filter on (usually date), keep partitions coarse
enough that files stay large, and always include the partition column in your `WHERE`
clause so the engine can skip the rest.
