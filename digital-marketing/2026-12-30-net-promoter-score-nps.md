# Net Promoter Score (NPS): Calculating and Reading It Properly

**Date:** 2026-12-30 · **Category:** Digital Marketing

## What it is
**NPS** is a customer-loyalty metric built from one survey question:
*"How likely are you to recommend us to a friend or colleague?"* answered on a
**0-10** scale. Answers are grouped into three buckets:

| Score | Group | Meaning |
|---|---|---|
| 9-10 | Promoters | Enthusiastic, likely to refer others |
| 7-8 | Passives | Satisfied but not loyal |
| 0-6 | Detractors | Unhappy, may churn or warn others |

**NPS = % promoters − % detractors**, so it ranges from −100 to +100.
Passives count in the total but in neither percentage.

## Why it matters
- It is quick to answer, so response rates are higher than long surveys.
- Many companies track it monthly or quarterly, and it is often tied to retention and
  word-of-mouth growth.
- The follow-up question (*"What is the main reason for your score?"*) is usually more
  useful than the number, because it tells you what to fix.

## Key points
- NPS is **not an average** of the 0-10 scores. Moving someone from 0 to 6 changes
  nothing; moving them from 8 to 9 adds to the score.
- **Small samples are noisy.** With 150 responses the margin of error is often
  ±10-13 points, so a 3-point drop is usually not a real change.
- **Who you ask matters**: surveying only happy, active users inflates the score.
  Send it at a consistent moment (e.g. 30 days after purchase) to a random sample.
- Compare **against your own history** and by segment (plan, country, channel)
  rather than chasing an industry number; benchmarks vary widely by sector.
- Close the loop: contact detractors quickly, and ask promoters for reviews or referrals.

## Example: NPS with a margin of error in Python
Treat each answer as +1 (promoter), 0 (passive) or −1 (detractor). NPS is their mean
× 100, so the usual standard-error formula gives a 95% confidence range.
```python
from math import sqrt

def nps(scores):
    n = len(scores)
    promoters = sum(s >= 9 for s in scores) / n
    detractors = sum(s <= 6 for s in scores) / n
    score = (promoters - detractors) * 100
    variance = promoters + detractors - (promoters - detractors) ** 2
    margin = 1.96 * sqrt(variance / n) * 100
    return round(score, 1), round(margin, 1)

q3 = [10]*48 + [9]*22 + [8]*30 + [7]*20 + [6]*12 + [5]*8 + [3]*6 + [0]*4
q4 = [10]*45 + [9]*25 + [8]*28 + [7]*18 + [6]*14 + [5]*9 + [3]*7 + [1]*4

print(len(q3), nps(q3))   # 150 (26.7, 12.4)
print(len(q4), nps(q4))   # 150 (24.0, 12.8)
```
Q3: 70 promoters (46.7%) and 30 detractors (20.0%) → NPS 26.7 ± 12.4.
Q4: 70 promoters and 34 detractors → NPS 24.0 ± 12.8.

The headline says "NPS fell 2.7 points", but the ranges overlap almost completely.
The useful action is reading the comments from the 34 detractors, not reporting a decline.

## Takeaway
NPS = % promoters − % detractors on a 0-10 question. Always report the sample size and
margin of error, survey a consistent random group, track trends by segment, and spend
most of your effort on the "why" answers.
