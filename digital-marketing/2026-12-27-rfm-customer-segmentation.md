# RFM Analysis: Segmenting Customers by Recency, Frequency and Monetary Value

**Date:** 2026-12-27 · **Category:** Digital Marketing

## What it is
RFM is a simple way to group customers using only their order history:
- **Recency (R):** how many days since their last purchase. Lower is better.
- **Frequency (F):** how many orders they have placed.
- **Monetary (M):** how much they have spent in total.

Each customer gets a score (often 1–3 or 1–5) on each dimension, and the combination
maps to a segment such as "Champion", "New" or "At risk".

## Why it matters
- Sending the same email to everyone wastes budget and annoys loyal buyers. RFM tells
  you who should get a thank-you, who needs a win-back offer and who should not get a
  discount at all.
- It needs no machine learning, only an orders table, so a small business can run it
  in a spreadsheet or a few lines of pandas.
- Segments are easy to explain to non-technical teammates, which makes them easy to act on.

## How it works
1. Pick a reference date (usually today) and a time window, such as the last 12 months.
2. For each customer compute recency, frequency and monetary value.
3. Turn each value into a score. Quantiles work for recency and spend; frequency has
   many ties (lots of one-time buyers), so fixed bins such as 1 / 2–3 / 4+ work better.
4. Name segments from score combinations and choose one action per segment:

| Segment | Typical pattern | Action |
|---|---|---|
| Champion | High R, high F | Early access, referral ask, no discount needed |
| New | High R, F = 1 | Onboarding emails, push a second purchase |
| At risk (was valuable) | Low R, high M | Personal win-back offer |
| Lapsed | Low R, low F and M | Cheap reminder or remove from paid campaigns |

## Example
```python
from datetime import date
import pandas as pd

orders = pd.DataFrame({
    "customer": ["asha", "asha", "asha", "ravi", "ravi", "meena", "john", "john",
                 "john", "john", "priya", "karan"],
    "order_date": pd.to_datetime([
        "2026-12-20", "2026-11-02", "2026-09-15", "2026-12-10", "2026-06-01",
        "2026-03-05", "2026-12-24", "2026-12-01", "2026-11-11", "2026-10-03",
        "2026-12-22", "2026-07-19"]),
    "amount": [1200, 800, 950, 400, 300, 2500, 1500, 1100, 900, 1300, 250, 600],
})

today = pd.Timestamp(date(2026, 12, 27))
rfm = orders.groupby("customer").agg(
    recency=("order_date", lambda d: (today - d.max()).days),
    frequency=("order_date", "count"),
    monetary=("amount", "sum"),
)

# R and M use quantiles (rank first so ties don't break qcut); low recency is GOOD,
# so its labels are reversed. Frequency uses fixed bins: 1, 2-3, 4+ orders.
rfm["R"] = pd.qcut(rfm["recency"].rank(method="first"), 3, labels=[3, 2, 1]).astype(int)
rfm["F"] = pd.cut(rfm["frequency"], bins=[0, 1, 3, float("inf")], labels=[1, 2, 3]).astype(int)
rfm["M"] = pd.qcut(rfm["monetary"].rank(method="first"), 3, labels=[1, 2, 3]).astype(int)

def segment(row):
    if row.R == 3 and row.F == 3:
        return "Champion"
    if row.R == 3 and row.F == 1:
        return "New"
    if row.R == 1 and row.M >= 2:
        return "At risk (was valuable)"
    if row.R == 1:
        return "Lapsed"
    return "Regular"

rfm["segment"] = rfm.apply(segment, axis=1)
print(rfm.sort_values(["R", "F", "M"], ascending=False).to_string())
```
Output:
```
          recency  frequency  monetary  R  F  M                 segment
customer                                                               
john            3          4      4800  3  3  3                Champion
priya           5          1       250  3  1  1                     New
asha            7          3      2950  2  2  3                 Regular
ravi           17          2       700  2  2  2                 Regular
meena         297          1      2500  1  1  2  At risk (was valuable)
karan         161          1       600  1  1  1                  Lapsed
```
Meena placed one big order and then went quiet, so she is worth a personal win-back
email; Karan is a cheap reminder at most.

## Takeaway
RFM turns an orders table into a handful of segments, each with a clear action. Re-run
it every month, because customers move between segments, and that movement (a Champion
slipping to At risk) is the signal to act on.
