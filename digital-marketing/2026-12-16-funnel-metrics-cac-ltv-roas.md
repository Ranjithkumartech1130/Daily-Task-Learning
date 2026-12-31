# Funnel Metrics: CTR, Conversion Rate, CAC, ROAS and LTV

**Date:** 2026-12-16 · **Category:** Digital Marketing

## What it is
A marketing funnel follows people from first seeing an ad to paying. A few
simple ratios tell you where people drop off and whether the spend is worth it:

| Metric | Formula | Answers |
|---|---|---|
| CTR (click-through rate) | clicks ÷ impressions | Is the ad/creative interesting? |
| CPC (cost per click) | spend ÷ clicks | How expensive is traffic? |
| Conversion rate | conversions ÷ clicks (or visitors) | Does the landing page work? |
| CAC (customer acquisition cost) | spend ÷ new customers | What does one customer cost? |
| ROAS (return on ad spend) | revenue from ads ÷ ad spend | Revenue per rupee spent |
| LTV (lifetime value) | avg order value × orders per year × gross margin × years retained | Profit one customer brings over time |

## Why it matters
- Looking at only one number misleads. A cheap CPC is useless if nobody buys.
- Each stage points to a different fix: low CTR → creative/targeting; low
  landing conversion → page, offer or speed; low close rate → pricing, onboarding
  or sales follow-up.
- **LTV : CAC** shows if growth is sustainable. If one customer is worth less than
  it costs to get them, more ad spend only loses money faster.

## Key points
- ROAS uses **revenue**, LTV here uses **profit (margin)**. Do not compare them
  directly without adjusting for margin.
- A first-purchase ROAS below break-even can still be fine if customers keep
  buying (high LTV), as long as you have the cash to wait.
- Keep attribution consistent (same window and model) when comparing campaigns.
- Track metrics per channel/campaign using UTM tags; a blended average hides
  the losing campaigns.
- Payback period = CAC ÷ monthly gross profit per customer. Shorter is safer.

## Example: one month of a small D2C campaign
```python
spend = 50_000          # ad spend in INR
impressions = 400_000
clicks = 6_000
signups = 480
customers = 60
avg_order_value = 1_500
orders_per_customer_per_year = 4
gross_margin = 0.40
customer_lifetime_years = 2

ctr = clicks / impressions
cpc = spend / clicks
signup_rate = signups / clicks
close_rate = customers / signups
cac = spend / customers
roas = customers * avg_order_value / spend            # first-order revenue only
ltv = avg_order_value * orders_per_customer_per_year * gross_margin * customer_lifetime_years

print(f"CTR {ctr:.2%} | CPC Rs {cpc:.2f} | Signup {signup_rate:.2%} | Close {close_rate:.2%}")
print(f"CAC Rs {cac:,.0f} | ROAS {roas:.2f}x | LTV Rs {ltv:,.0f} | LTV:CAC {ltv / cac:.1f}:1")
```
Output:
```
CTR 1.50% | CPC Rs 8.33 | Signup 8.00% | Close 12.50%
CAC Rs 833 | ROAS 1.80x | LTV Rs 4,800 | LTV:CAC 5.8:1
```
Reading it: first-order ROAS is 1.8x, but with a 40% margin the first order
earns only Rs 600 of profit, less than the Rs 833 CAC. The business still wins
because repeat purchases push LTV to Rs 4,800. The weakest stage is the 12.5%
close rate, so improving onboarding or the first-order offer is the best next test.

## Takeaway
Measure every stage of the funnel, judge spend by CAC against margin-based LTV,
and fix the stage with the biggest drop-off before buying more traffic.

## Common mistakes
- **Blended CAC only.** Dividing all spend by all new customers mixes in organic,
  referral and repeat buyers, so paid channels look cheaper than they are. Track
  paid CAC per channel alongside the blended number.
- **Using revenue LTV against CAC.** An LTV built on revenue instead of gross
  margin overstates value; a "3:1" ratio on revenue can be under 1:1 on profit for
  a low-margin product.
- **Leaving costs out of CAC.** Agency fees, creative production, tools and sales
  salaries are part of acquiring customers. Ad spend alone flatters the number.
- **Guessing lifetime too early.** A two-month-old product can't know customers
  stay "2 years". Base LTV on observed cohort retention and update it as data comes in.
- **Mixing attribution windows.** Comparing a campaign measured on 7-day click with
  one measured on 28-day click makes the longer window look better for no real
  reason. Use the same window and model everywhere.
