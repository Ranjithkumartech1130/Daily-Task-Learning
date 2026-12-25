# Reranking Search Results with Cross-Encoders

**Date:** 2026-12-25 · **Category:** AI

## What it is
**Reranking** is a second pass over retrieved documents: a fast retriever (vector search,
BM25 or hybrid) pulls the top ~50 candidates, then a slower, more accurate model rescores
them and you keep only the best few for the LLM prompt. The most common reranker is a
**cross-encoder**: a transformer that reads the query and one document *together* and
outputs a single relevance score.

## Why it matters
- Embedding search is good at recall but often orders results imperfectly; the truly best
  chunk may sit at rank 9 and get cut from the prompt.
- Feeding the LLM fewer, better chunks lowers cost and reduces answers built on
  irrelevant context.
- Adding a reranker is often one of the cheapest quality wins in a RAG pipeline, and it
  plugs straight into the Recall@k / MRR evaluation from earlier notes.

## How it works
- **Bi-encoder (retriever):** query and documents are embedded *separately*; document
  vectors are precomputed, so searching millions is fast. But the model never sees the
  query and document side by side.
- **Cross-encoder (reranker):** input is `[query] [SEP] [document]`; attention runs across
  both, so it catches word order, negation and exact matches. Nothing can be precomputed,
  so it is only practical for tens of candidates, not millions.
- **Two-stage pipeline:** retrieve top-k (e.g. 50) → rerank → keep top-n (e.g. 5).
- Tune `k`: too small and the reranker can't recover documents the retriever missed; too
  large and latency grows linearly (one model pass per pair).
- Options: open models such as the MS MARCO cross-encoders loaded with
  `sentence-transformers`, or hosted rerank APIs from several vendors. Measure on your
  own queries before and after; don't assume.

## Example
The reranking step with the `sentence-transformers` library
(`pip install sentence-transformers`; the model downloads from Hugging Face on first use):
```python
from sentence_transformers import CrossEncoder

reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2")

def rerank(query, candidates, top_n=3):
    pairs = [(query, doc) for doc in candidates]
    scores = reranker.predict(pairs)            # one relevance score per pair
    ranked = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
    return ranked[:top_n]

query = "How do I roll back a Kubernetes deployment?"
candidates = [                                  # e.g. top results from vector search
    "Kubernetes deployments support rolling updates with maxSurge and maxUnavailable.",
    "Use kubectl rollout undo deployment/<name> to return to the previous revision.",
    "Docker multi-stage builds keep production images small.",
    "kubectl rollout history shows past revisions you can roll back to with --to-revision.",
]
for doc, score in rerank(query, candidates):
    print(f"{score:7.2f}  {doc}")
```
The point to check in the output is whether the sentences that actually answer the
question (the `kubectl rollout` ones) rank above those that only share keywords. Scores
from this model are raw outputs (logits), so compare them within one query rather than
treating them as probabilities.

## Takeaway
Retrieve wide with a fast bi-encoder, then rerank narrow with a cross-encoder. It trades a
little latency for noticeably better context, and you can verify the gain with the same
retrieval metrics you already track.
