# A/B Testing Landing Pages and Statistical Significance

**Date:** 2026-12-14 · **Category:** Digital Marketing

## What it is
An **A/B test** shows two versions of a page (A = current, B = change) to randomly
split visitors and compares a single goal metric, usually the **conversion rate**
(sign-ups ÷ visitors). **Statistical significance** tells you whether the
difference is likely real or just random noise.

## Why it matters
With small numbers, random luck easily produces a "winner". Teams that ship every
lucky result end up with pages that are no better, plus false confidence. A simple
significance check turns opinions ("I like the green button") into evidence.

## How it works / key points
1. **One hypothesis, one metric**: "A shorter form will raise sign-up rate."
2. **Estimate sample size first.** Small expected lifts need many visitors.
   Roughly, detecting a lift from 5% to 6% needs several thousand visitors per variant.
3. **Split randomly and keep users in the same variant** (cookie or user ID).
4. **Run for full weeks** so weekday/weekend behaviour is balanced.
5. **Don't peek and stop early** the first time p < 0.05; that inflates false wins.
   Decide the sample size or duration up front.
6. **Test**: for conversion rates, a two-proportion z-test is the standard check.
   p-value < 0.05 → the difference is unlikely to be pure chance.
7. Also look at the **confidence interval** of the lift: "+1.2 points, somewhere
   between +0.2 and +2.2" is more useful than a yes/no.

## Example: checking a result in Python (standard library only)
```python
from math import sqrt
from statistics import NormalDist

def ab_test(conv_a, n_a, conv_b, n_b, alpha=0.05):
    p_a, p_b = conv_a / n_a, conv_b / n_b
    pooled = (conv_a + conv_b) / (n_a + n_b)
    se_pooled = sqrt(pooled * (1 - pooled) * (1 / n_a + 1 / n_b))
    z = (p_b - p_a) / se_pooled
    p_value = 2 * (1 - NormalDist().cdf(abs(z)))           # two-sided

    se_diff = sqrt(p_a * (1 - p_a) / n_a + p_b * (1 - p_b) / n_b)
    margin = NormalDist().inv_cdf(1 - alpha / 2) * se_diff
    diff = p_b - p_a
    return {
        "rate_A": f"{p_a:.2%}", "rate_B": f"{p_b:.2%}",
        "lift": f"{diff:+.2%}",
        "95% CI": (f"{diff - margin:+.2%}", f"{diff + margin:+.2%}"),
        "p_value": round(p_value, 4),
        "significant": p_value < alpha,
    }

print(ab_test(conv_a=200, n_a=4000, conv_b=250, n_b=4000))
# rate_A 5.00%, rate_B 6.25%, lift +1.25%, CI (+0.24%, +2.26%), p_value 0.0153, significant True

print(ab_test(conv_a=20, n_a=400, conv_b=25, n_b=400))
# same rates, 10x fewer visitors -> CI (-1.94%, +4.44%), p_value 0.4429, significant False
```
Same conversion rates, very different conclusions: sample size decides whether a
difference can be trusted.

## Takeaway
Pick one metric, size the test before starting, run full weeks, don't stop early,
and only call a winner when the p-value and confidence interval support it.

## Practice questions
1. After two days, variant B is ahead with p = 0.03. Your manager wants to stop the test
   and ship B. What is the risk?
2. Variant B shows +0.8 points with a 95% CI of (-0.3%, +1.9%). How would you report it?
3. You tested 10 different button colours against the control, and one has p = 0.04.
   Is that convincing?
4. Users are split by session instead of by user ID, so a returning visitor can see both
   versions. Why is that a problem?

<details>
<summary>Answers</summary>

1. Peeking: checking repeatedly and stopping at the first p < 0.05 raises the real false
   positive rate well above 5%. Two days also misses the weekday/weekend pattern. Run to
   the planned sample size and full weeks.
2. "Not significant: the true effect could be anywhere from slightly negative to about
   +2 points." The data can't rule out zero, so either keep the current page or run a
   larger test if the possible upside is worth it.
3. Not on its own. With 10 comparisons at alpha 0.05, there is about a 40% chance that at
   least one looks significant by luck (1 - 0.95^10 ≈ 0.40). Correct for multiple
   comparisons (e.g. Bonferroni: 0.05 / 10 = 0.005) or re-test the winner.
4. The groups are no longer independent: people who saw both versions blur the
   difference, and frequent visitors are counted many times. Assign by a stable user ID
   or cookie so each person stays in one variant.
</details>
