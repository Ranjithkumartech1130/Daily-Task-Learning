# Few-Shot Prompting: Choosing and Ordering Examples

**Date:** 2026-12-26 · **Category:** AI

## What it is
**Few-shot prompting** means putting a handful of worked examples (input → ideal output)
into the prompt before the real input, so the model copies the pattern. **Zero-shot** gives
only instructions; **one-shot** gives a single example. No training is involved: the
examples live in the context window and are sent with every request.

## Why it matters
- Examples show things that are hard to describe in words: the exact label names, output
  format, tone, length and edge cases.
- It is the cheapest way to improve a classifier or extractor before considering
  fine-tuning.
- Badly chosen examples can hurt: the model may copy their quirks, favour the most
  frequent label, or overfit to surface wording.

## Key points
- **Instructions first, examples second.** Say what the task is and list the allowed
  outputs; the examples then demonstrate it.
- **Cover every label/case** at least once, including a tricky one (e.g. a message that
  mentions a feature but is really a bug report).
- **Keep the format identical** across examples and the real query, so the model knows
  exactly where its answer goes.
- **Balance and shuffle.** If most examples share one label or the last example always has
  the same label, outputs drift toward it.
- **Pick examples dynamically.** With a larger pool, choose the examples most similar to
  the incoming query (by embeddings, or even word overlap) instead of a fixed set.
- **Chat format:** each example can be a user message plus an assistant reply, which keeps
  the "answer" slot unambiguous.
- **Measure.** Keep a small labelled test set and compare zero-shot vs few-shot accuracy;
  more examples cost more tokens and do not always help.

## Example: dynamic few-shot selection for a feedback classifier
```python
EXAMPLES = [
    {"text": "The app crashes every time I open settings", "label": "bug"},
    {"text": "Please add a dark mode option", "label": "feature_request"},
    {"text": "How do I export my data to CSV?", "label": "question"},
    {"text": "Login button does nothing on Android", "label": "bug"},
    {"text": "It would be great to schedule reports weekly", "label": "feature_request"},
    {"text": "Where can I change my billing address?", "label": "question"},
]

def words(s):
    return set(s.lower().replace("?", "").split())

def pick_examples(query, k=3):
    """Pick the k examples that share the most words with the query (Jaccard)."""
    q = words(query)
    score = lambda ex: len(q & words(ex["text"])) / len(q | words(ex["text"]))
    chosen = sorted(EXAMPLES, key=score, reverse=True)[:k]
    labels = {ex["label"] for ex in chosen}
    for ex in EXAMPLES:                       # make sure every label appears once
        if ex["label"] not in labels:
            chosen.append(ex)
            labels.add(ex["label"])
    return chosen

def build_messages(query):
    msgs = [{"role": "system", "content":
             "Classify the user feedback. Reply with exactly one label: "
             "bug, feature_request or question."}]
    for ex in pick_examples(query):           # user turn + ideal assistant answer
        msgs.append({"role": "user", "content": ex["text"]})
        msgs.append({"role": "assistant", "content": ex["label"]})
    msgs.append({"role": "user", "content": query})
    return msgs

for m in build_messages("The export button crashes the app"):
    print(f'{m["role"]:>9}: {m["content"]}')
```
For the query about a crash, the three closest examples are the two bug reports and the
export question; the label-coverage loop then adds a feature request so the model still
sees all three options. The `msgs` list can
be passed to any chat-style LLM API. In a real system, replace word overlap with embedding
similarity (see the embeddings note).

## Takeaway
Few-shot examples are a specification by demonstration. Make them consistent, balanced and
relevant to the query, and check on a test set that they actually help.
