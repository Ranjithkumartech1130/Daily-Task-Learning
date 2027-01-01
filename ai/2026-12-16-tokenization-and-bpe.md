# Tokenization and Byte-Pair Encoding (BPE) in LLMs

**Date:** 2026-12-16 · **Category:** AI

## What it is
LLMs never see raw text. A **tokenizer** first splits text into **tokens**
(whole words, pieces of words, punctuation or bytes) and maps each one to an
integer ID. The model reads and writes these IDs.

**Byte-Pair Encoding (BPE)** is the most common way to build that vocabulary:
start from single characters (or bytes) and repeatedly merge the pair that
appears most often in the training text, until the vocabulary is the size you want.

## Why it matters
- **Context limits and pricing are counted in tokens, not words.** Knowing roughly
  how text turns into tokens helps you estimate cost and fit prompts in the window.
- Common English words are often one token; rare words, code, numbers and many
  non-English scripts split into several tokens, so the same idea can "cost" more.
- Odd model behaviour (bad at counting letters, reversing strings, simple
  arithmetic on long numbers) often comes from how the input was split.

## How it works
1. Split the training text into words and each word into characters, with an
   end-of-word marker.
2. Count every adjacent pair of symbols across the corpus.
3. Merge the most frequent pair into a new symbol and add it to the vocabulary.
4. Repeat steps 2–3 for a fixed number of merges.
5. To tokenize new text, apply the learned merges in the same order.

Byte-level BPE starts from the 256 possible bytes instead of characters, so any
input (emoji, any language) can be encoded and there is no "unknown" token.

## Example: a toy BPE trainer in Python
```python
from collections import Counter

def get_pair_counts(words):
    counts = Counter()
    for word, freq in words.items():
        symbols = word.split()
        for a, b in zip(symbols, symbols[1:]):
            counts[(a, b)] += freq
    return counts

def merge_pair(pair, words):
    a, b = pair
    merged = {}
    for word, freq in words.items():
        symbols = word.split()
        out, i = [], 0
        while i < len(symbols):
            if i < len(symbols) - 1 and symbols[i] == a and symbols[i + 1] == b:
                out.append(a + b)
                i += 2
            else:
                out.append(symbols[i])
                i += 1
        merged[" ".join(out)] = freq
    return merged

# word -> how often it appears; start from single characters plus an end marker
corpus = {"low": 5, "lower": 2, "newest": 6, "widest": 3}
words = {" ".join(w) + " </w>": f for w, f in corpus.items()}

for step in range(1, 6):
    pairs = get_pair_counts(words)
    best = max(pairs, key=pairs.get)
    words = merge_pair(best, words)
    print(f"merge {step}: {best} -> {''.join(best)}")

print(words)
```
Output:
```
merge 1: ('e', 's') -> es
merge 2: ('es', 't') -> est
merge 3: ('est', '</w>') -> est</w>
merge 4: ('l', 'o') -> lo
merge 5: ('lo', 'w') -> low
{'low </w>': 5, 'low e r </w>': 2, 'n e w est</w>': 6, 'w i d est</w>': 3}
```
The suffix "est" and the word "low" became single tokens because they were frequent.

## Practice questions
1. Why does a byte-level BPE tokenizer never need an "unknown" token?
2. In the toy trainer, what is merge 6, and why could a different implementation pick
   a different pair at that step?
3. A model is asked how many times the letter "r" appears in a long word and gets it
   wrong. How can tokenization explain this?
4. The same sentence written in English and in a less common script costs noticeably
   more tokens in the second case. Why?

<details>
<summary>Answers</summary>

1. It starts from all 256 possible byte values, and every string is a sequence of
   bytes. In the worst case a rare character is encoded as several byte tokens, but it
   can always be encoded.
2. Running the loop for one more step gives `('n', 'e') -> ne` with count 6. It is
   tied with `('e', 'w')` and `('w', 'est</w>')` (both 6); `max()` returns the first
   pair it counted. Real tokenizers need a fixed tie-break rule so training is
   reproducible.
3. The model sees a few multi-letter token IDs, not individual letters, so the letters
   inside a token aren't directly visible to it. It has to have learned spelling
   indirectly, which is unreliable.
4. BPE merges are learned from the training text. Scripts that appear less often get
   fewer merges, so their words are split into many small pieces (often single bytes),
   which means more tokens, more cost and less text fitting in the context window.
</details>

## Takeaway
Tokens are learned chunks of frequent character sequences. Think in tokens when
you budget prompts, and remember that rare words, numbers and some languages split
into more pieces than you expect.
