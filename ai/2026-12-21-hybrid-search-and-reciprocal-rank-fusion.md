# Hybrid Search for RAG: BM25 + Vectors with Reciprocal Rank Fusion

**Date:** 2026-12-21 · **Category:** AI

## What it is
Hybrid search runs two retrievers on the same query and merges their results:
- **Keyword search (BM25):** scores documents by how often the exact query words appear,
  weighted so rare words count more and long documents don't win just by being long.
- **Vector (semantic) search:** compares embeddings, so it finds documents with the same
  *meaning* even when the words are different.

The two ranked lists are then merged, most often with **Reciprocal Rank Fusion (RRF)**.

## Why it matters
Each retriever fails in a different way. Vector search is great for "how do I get back into
my account" → "forgot password" but weak on exact tokens like error codes, product SKUs,
function names or people's names. BM25 is the opposite. In a RAG system, a missed document
at retrieval time means the LLM never sees it, so combining both is a cheap, reliable boost.

## How it works
1. Send the query to BM25 and to the vector index; take the top N (e.g. 20–50) from each.
2. Fuse the lists. RRF gives each document a score of `1 / (k + rank)` from every list it
   appears in, and adds them up. `k` is a constant (60 is the usual default, from the
   original RRF paper) that stops the top-1 position from dominating.
3. Sort by fused score, keep the top few, and optionally pass them to a reranker
   (a cross-encoder) before sending them to the LLM.

Key points:
- RRF uses **ranks, not raw scores**, so you don't have to normalize BM25 scores against
  cosine similarities, which live on completely different scales.
- A document ranked moderately high in *both* lists usually beats one that is #1 in only one.
- Many vector databases and search engines now offer hybrid search built in; it is still
  worth understanding the fusion step so you can debug odd rankings.
- Evaluate with a small labelled set (query → relevant doc IDs) and compare recall@k for
  BM25-only, vector-only and hybrid before deciding.

## Example
```python
from collections import defaultdict

def rrf(rankings, k=60, top_n=5):
    """Fuse several ranked lists of doc IDs with Reciprocal Rank Fusion."""
    scores = defaultdict(float)
    for ranking in rankings:
        for rank, doc_id in enumerate(ranking, start=1):
            scores[doc_id] += 1.0 / (k + rank)
    return sorted(scores.items(), key=lambda kv: kv[1], reverse=True)[:top_n]

# Query: "reset password error E1042"
bm25_hits   = ["doc_e1042", "doc_errors_list", "doc_login", "doc_billing"]
vector_hits = ["doc_forgot_pw", "doc_login", "doc_e1042", "doc_2fa"]

for doc_id, score in rrf([bm25_hits, vector_hits]):
    print(f"{doc_id:<16} {score:.4f}")
```
Output:
```
doc_e1042        0.0323
doc_login        0.0320
doc_forgot_pw    0.0164
doc_errors_list  0.0161
doc_billing      0.0156
```
`doc_e1042` (exact error code, found by BM25) and `doc_login` (found by both) rise to
the top, while the semantic-only `doc_forgot_pw` still makes the shortlist.

## Takeaway
Use keyword search for exact terms and vectors for meaning, then fuse with RRF. It is a few
lines of code, needs no score tuning, and usually improves RAG recall over either one alone.
