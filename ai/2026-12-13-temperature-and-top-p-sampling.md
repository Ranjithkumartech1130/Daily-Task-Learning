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

## Further example: why top-p adapts and top-k doesn't
Top-k always keeps exactly k tokens. Top-p keeps however many tokens are needed to
reach probability p, so it keeps **few** tokens when the model is sure and **many** when
it is unsure. This script compares them on two next-token distributions:
```python
import numpy as np

tokens = ["the", "a", "my", "this", "our", "that", "zebra"]

def softmax(x):
    e = np.exp(x - x.max())
    return e / e.sum()

def top_k_keep(probs, k):
    return set(np.argsort(probs)[::-1][:k])

def top_p_keep(probs, p):
    order = np.argsort(probs)[::-1]
    cum = np.cumsum(probs[order])
    return set(order[: np.searchsorted(cum, p) + 1])

confident = softmax(np.array([6.0, 2.0, 1.5, 1.0, 0.8, 0.5, -2.0]))
uncertain = softmax(np.array([1.2, 1.1, 1.0, 1.0, 0.9, 0.9, -2.0]))

for name, probs in [("confident", confident), ("uncertain", uncertain)]:
    k3 = [tokens[i] for i in sorted(top_k_keep(probs, 3))]
    p9 = [tokens[i] for i in sorted(top_p_keep(probs, 0.9))]
    print(f"{name:9} top-k=3 keeps {len(k3)}: {k3}")
    print(f"{'':9} top-p=0.9 keeps {len(p9)}: {p9}")
```
Output:
```
confident top-k=3 keeps 3: ['the', 'a', 'my']
          top-p=0.9 keeps 1: ['the']
uncertain top-k=3 keeps 3: ['the', 'a', 'my']
          top-p=0.9 keeps 6: ['the', 'a', 'my', 'this', 'our', 'that']
```
When the model is confident, top-k=3 still lets two unlikely tokens through; when it is
unsure, top-k=3 throws away three perfectly reasonable options. Top-p adapts to both cases.
In both cases the nonsense token "zebra" is cut.
