# Semantic Caching for LLM Apps

**Date:** 2026-12-31 · **Category:** AI

## What it is
A normal cache only returns a stored answer when the key matches **exactly**. A
**semantic cache** stores past prompts as embeddings and returns the saved answer
when a new prompt is **close enough in meaning** (cosine similarity above a
threshold), even if the wording differs: "How do I reset my password?" and
"How can I reset my password?" can share one answer.

## Why it matters
- LLM calls are slow (often seconds) and cost money per token. Support bots, FAQ
  assistants and internal help tools get the same questions again and again.
- A cache hit answers in milliseconds and costs only one embedding lookup.
- It also makes answers to common questions more consistent.

## How it works / key points
1. Embed the incoming prompt.
2. Search stored prompt embeddings for the nearest neighbour (a vector DB, or a
   NumPy matrix for small caches).
3. If similarity ≥ threshold → return the cached answer. Otherwise call the LLM,
   then store (embedding, answer).
- **The threshold is the whole game.** Too low and "reset my password" may answer
  "delete my account" (a wrong answer delivered confidently). Too high and you never
  hit. Tune it on real logged prompt pairs labelled same/different.
- **Scope the cache key**: include anything that changes the answer, such as user
  ID or tenant for personal data, model version, system prompt version and language.
  Never share cached answers that contain one user's private data.
- Add a **TTL** so answers about prices, stock or policies expire.
- Skip caching for prompts with tool calls, randomness you want to keep, or long
  multi-turn context (the last message alone doesn't capture the question).

## Example: a tiny semantic cache with NumPy
```python
import hashlib
import numpy as np

DIM = 256

def embed(text: str) -> np.ndarray:
    """Toy embedding: hashed bag of words, L2-normalised.
    In a real app call your embedding model here."""
    v = np.zeros(DIM)
    for word in text.lower().replace("?", "").split():
        idx = int(hashlib.md5(word.encode()).hexdigest(), 16) % DIM
        v[idx] += 1
    return v / np.linalg.norm(v)

class SemanticCache:
    def __init__(self, threshold=0.8):
        self.threshold = threshold
        self.keys, self.values = [], []

    def get(self, prompt):
        if not self.keys:
            return None, 0.0
        sims = np.array(self.keys) @ embed(prompt)   # cosine: all vectors are unit length
        best = int(sims.argmax())
        if sims[best] >= self.threshold:
            return self.values[best], float(sims[best])
        return None, float(sims[best])

    def put(self, prompt, answer):
        self.keys.append(embed(prompt))
        self.values.append(answer)

calls = 0
def call_llm(prompt):
    global calls
    calls += 1
    return f"<answer to: {prompt}>"

cache = SemanticCache(threshold=0.8)

def ask(prompt):
    answer, score = cache.get(prompt)
    if answer is not None:
        return f"HIT  ({score:.2f}) {answer}"
    answer = call_llm(prompt)
    cache.put(prompt, answer)
    return f"MISS ({score:.2f}) {answer}"

for p in ["How do I reset my password?", "how do I reset my password",
          "How can I reset my password?", "How do I delete my account?"]:
    print(ask(p))
print("LLM calls:", calls)
```
Output:
```
MISS (0.00) <answer to: How do I reset my password?>
HIT  (1.00) <answer to: How do I reset my password?>
HIT  (0.87) <answer to: How do I reset my password?>
MISS (0.67) <answer to: How do I delete my account?>
LLM calls: 2
```
Notice the "delete my account" prompt still scored 0.67 against "reset my
password" because they share most words. With a threshold of 0.6 it would have
got the wrong answer, which is why the threshold must be tested, not guessed.
A real embedding model separates meaning better than this word-hashing toy.

## Takeaway
A semantic cache trades a little risk of wrong hits for big savings in latency and
cost. Tune the similarity threshold on real data, scope keys by user, model and
prompt version, and expire answers that go stale.
