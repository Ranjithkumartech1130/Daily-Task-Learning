# Marketing Attribution Models: Who Gets Credit for a Sale?

**Date:** 2026-12-24 · **Category:** Digital Marketing

## What it is
A customer often touches several channels before buying: an Instagram ad, a Google search,
an email, a paid search click. An **attribution model** is the rule that splits the credit
(and the revenue) for that conversion between those touchpoints.

## Why it matters
Budget follows credit. If you only look at last-click, channels that start the journey
(social, video, display) look useless and get cut, and later the brand-search and email
numbers fall too. Knowing how each model is biased stops you from drawing the wrong
conclusion from one report.

## Key points
| Model | Rule | Biased towards |
|---|---|---|
| First-touch | 100% to the first touchpoint | Awareness channels |
| Last-touch | 100% to the final touchpoint | Search, email, retargeting |
| Linear | Equal share to every touchpoint | Long journeys |
| Position-based (U-shaped) | 40% first, 40% last, 20% shared by the middle | Openers and closers |
| Time-decay | More credit the closer to the conversion | Late-stage channels |
| Data-driven | Statistical model learned from converting and non-converting paths | Needs enough data |

- **In Google Analytics 4 and Google Ads**, the first-click, linear, time-decay and
  position-based models were retired in 2023. Data-driven and last-click models remain, so
  rule-based comparisons now have to be done on your own exported data.
- All of these only see **tracked** touchpoints. Word of mouth, offline ads and
  cross-device gaps are invisible, so treat attribution as a guide, not truth.
- To measure if a channel really *causes* sales, use incrementality tests (holdout or
  geo experiments) alongside attribution.
- Keep UTM tagging consistent; attribution is only as good as the channel labels.

## Example
One path before a ₹1,000 purchase (days before the conversion in brackets):
Instagram ad (9) → Google organic (4) → Email (1) → Google ads (0).

```python
from collections import defaultdict

path = [("Instagram ad", 9), ("Google organic", 4), ("Email", 1), ("Google ads", 0)]
value = 1000

def linear(path):
    out = defaultdict(float)
    for ch, _ in path:
        out[ch] += 1 / len(path)
    return out

def position_based(path, ends=0.4):
    out = defaultdict(float)
    out[path[0][0]] += ends
    out[path[-1][0]] += ends
    for ch, _ in path[1:-1]:
        out[ch] += (1 - 2 * ends) / (len(path) - 2)
    return out

def time_decay(path, half_life_days=7):
    w = [(ch, 0.5 ** (days / half_life_days)) for ch, days in path]
    total = sum(x for _, x in w)
    return {ch: x / total for ch, x in w}

for name, model in [("linear", linear), ("position", position_based), ("time-decay", time_decay)]:
    credit = model(path)
    print(f"{name:11}", ", ".join(f"{ch}: {credit[ch] * value:.0f}" for ch, _ in path))
```
Output (first-touch would give Instagram all 1000; last-touch would give Google ads all 1000):
```
linear      Instagram ad: 250, Google organic: 250, Email: 250, Google ads: 250
position    Instagram ad: 400, Google organic: 100, Email: 100, Google ads: 400
time-decay  Instagram ad: 137, Google organic: 225, Email: 303, Google ads: 335
```
The same sale makes Instagram worth anything from ₹0 to ₹1,000 depending on the model.

## Takeaway
Every attribution model is a rule with a bias. Compare a few models side by side, know
which one your tool uses by default, and confirm big budget decisions with an experiment.
