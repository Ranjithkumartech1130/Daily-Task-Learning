# Temperature and Top-p Sampling in LLMs

**Date:** 2026-12-13 · **Category:** AI

## What it is
At every step an LLM outputs a score (**logit**) for each token in its
vocabulary. These scores are turned into probabilities, and one token is picked.
**Temperature** and **top-p** are the two most common settings that control how
that pick is made, and therefore how predictable or creative the output is.

## Why it matters
- Same prompt, different settings: a factual extraction task wants stable,
  repeatable output; brainstorming wants variety.
- Many "the model is inconsistent" complaints are really sampling settings.
- Knowing what they do stops you from changing both at random.

## How it works
1. **Temperature (T)**: divide logits by T before softmax.
   - T < 1 sharpens the distribution (top token becomes more likely).
   - T > 1 flattens it (rare tokens get a bigger chance).
   - T near 0 behaves like greedy decoding: almost always the top token.
2. **Top-p (nucleus sampling)**: sort tokens by probability, keep the smallest set
   whose probabilities add up to at least p, renormalise, sample from that set.
   With p = 0.9 the long tail of unlikely tokens is cut off.
3. **Top-k** is a simpler cousin: keep only the k most likely tokens.

Common advice from API docs is to adjust **either** temperature **or** top-p, not
both at once, because their effects overlap.

## Example: seeing the effect with NumPy
```python
import numpy as np

tokens = ["Paris", "Lyon", "London", "pizza", "blue"]
logits = np.array([5.0, 3.0, 2.5, 0.5, 0.1])

def softmax(x):
    e = np.exp(x - x.max())
    return e / e.sum()

for T in [0.5, 1.0, 2.0]:
    p = softmax(logits / T)
    print(f"T={T}:", {t: round(float(v), 3) for t, v in zip(tokens, p)})

def top_p_filter(probs, p=0.9):
    order = np.argsort(probs)[::-1]
    cum = np.cumsum(probs[order])
    keep = order[: np.searchsorted(cum, p) + 1]
    out = np.zeros_like(probs)
    out[keep] = probs[keep]
    return out / out.sum()

probs = softmax(logits)
print("top-p 0.9 keeps:", [tokens[i] for i in np.flatnonzero(top_p_filter(probs, 0.9))])
# T=0.5 puts ~98% on "Paris"; T=2.0 spreads probability across all five.
# top-p 0.9 keeps: ['Paris', 'Lyon'] -> "pizza" and "blue" can never be picked
```

## Rules of thumb
| Task | Setting |
|---|---|
| Extraction, classification, code, JSON output | Low temperature (around 0–0.3) |
| General chat and writing | Provider defaults |
| Brainstorming, creative variations | Higher temperature, or top-p around 0.9–0.95 |

Even at temperature 0, outputs are not always byte-for-byte identical across
calls, so validate structured output instead of assuming it.

## Takeaway
Temperature reshapes the whole distribution; top-p cuts off its tail. Pick one knob,
start from the default, and lower it when you need consistency.
