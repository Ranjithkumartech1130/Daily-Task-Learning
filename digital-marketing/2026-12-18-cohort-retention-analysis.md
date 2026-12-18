# Cohort Retention Analysis

**Date:** 2026-12-18 · **Category:** Digital Marketing

## What it is
A **cohort** is a group of users who share a starting point, usually the month (or week)
they signed up or first bought. **Cohort retention analysis** tracks what share of each
group is still active 1, 2, 3… periods later, and shows it as a triangle-shaped table.

## Why it matters
Overall "active users" can grow just because you're buying lots of new users, while
everyone you acquired earlier is quietly leaving. Cohorts separate *acquisition* from
*retention*, so you can see:
- whether a product change or campaign made newer users stick better than older ones,
- which channel (from UTM data) brings users who stay, not just users who sign up,
- whether LTV estimates are realistic, since LTV depends directly on retention.

## How to read the table
- **Rows** = cohorts (when users joined). **Columns** = periods since joining (0, 1, 2…).
- Column 0 is always 100%: everyone is active in the period they joined.
- **Read across a row** to see how one cohort decays over time.
- **Read down a column** to compare cohorts at the same age. If month-1 retention rises for
  newer cohorts, something you changed is working.
- The bottom-right is empty because newer cohorts haven't reached those ages yet.
  Don't treat empty cells as 0%.
- A healthy product's curve **flattens** after the first drop. A curve that keeps falling
  towards zero means users don't find lasting value, and more ad spend won't fix that.
- Define "active" clearly (logged in, made a purchase, used the key feature) and keep that
  definition fixed. Changing it changes every number.

## Example: build a monthly retention table with pandas
```python
import pandas as pd

# One row per (user, month they were active)
events = pd.DataFrame({
    "user_id": [1, 1, 1, 1, 2, 2, 3, 4, 4, 4, 5, 6, 6, 7, 8, 8, 9, 10],
    "month":   ["2026-09", "2026-10", "2026-11", "2026-12", "2026-09", "2026-11",
                "2026-09", "2026-10", "2026-11", "2026-12", "2026-10", "2026-10",
                "2026-12", "2026-11", "2026-11", "2026-12", "2026-12", "2026-12"],
})
events["month"] = pd.PeriodIndex(events["month"], freq="M")

events["cohort"] = events.groupby("user_id")["month"].transform("min")   # first month
events["age"] = (events["month"] - events["cohort"]).apply(lambda d: d.n)  # months since

counts = events.groupby(["cohort", "age"])["user_id"].nunique().unstack(fill_value=0)
retention = counts.div(counts[0], axis=0)          # divide by cohort size

last = events["month"].max()                         # hide future (unobserved) cells
for cohort in retention.index:
    for age in retention.columns:
        if (cohort + age) > last:
            retention.loc[cohort, age] = float("nan")

print(retention.map(lambda v: "" if pd.isna(v) else f"{v:.0%}"))
```
Output:
```
age         0    1    2    3
cohort
2026-09  100%  33%  67%  33%
2026-10  100%  33%  67%
2026-11  100%  50%
2026-12  100%
```
Note the 67% in month 2: users can come back after skipping a month. This is
"active in period N" retention; a stricter variant counts only users active in *every* period.

Most analytics tools (GA4 Explorations, Mixpanel, Amplitude) have a built-in cohort or
retention report, but building it once by hand makes those reports much easier to trust.

## Takeaway
Group users by when they joined and track the share still active over time. Compare
columns to see if retention is improving, look for the curve to flatten, and judge channels
and campaigns by the cohorts they bring in, not just sign-up counts.
