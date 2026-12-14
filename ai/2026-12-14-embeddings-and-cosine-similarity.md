# Text Embeddings and Cosine Similarity

**Date:** 2026-12-14 · **Category:** AI

## What it is
An **embedding** is a list of numbers (a vector) that represents the meaning of a
piece of text. An embedding model is trained so that texts with similar meaning
end up close together in this vector space, even if they share no words:
"How do I reset my password?" lands near "I forgot my login credentials".

**Cosine similarity** measures how close two vectors point in the same direction:
`cos = (a · b) / (|a| × |b|)`, from -1 (opposite) through 0 (unrelated) to 1 (same).

## Why it matters
Embeddings power semantic search, the retrieval step in RAG, recommendations,
de-duplication, clustering and classification with very little labelled data.
Keyword search misses synonyms; embedding search matches meaning.

## Key points
- Typical vectors have hundreds to a few thousand dimensions; the exact size depends on the model.
- **Use the same model** for documents and queries. Vectors from different models
  are not comparable.
- If vectors are **normalised** to length 1, cosine similarity equals the plain dot
  product, which is faster. Many vector databases rely on this.
- Similarity scores are relative: rank results by score rather than trusting a fixed
  cut-off, and tune any threshold on your own data.
- Long documents are split into **chunks** before embedding, because one vector for
  a 50-page PDF blurs everything together.
- For large collections, vector databases use approximate nearest-neighbour indexes
  instead of comparing the query with every vector.

## Example: semantic search with toy vectors
Real embeddings come from a model; these small hand-made 4-d vectors
(dimensions loosely: *account, payment, shipping, greeting*) show the maths.
```python
from math import sqrt

def cosine(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (sqrt(sum(x * x for x in a)) * sqrt(sum(y * y for y in b)))

docs = {
    "Reset your password from the login page":   [0.9, 0.1, 0.0, 0.1],
    "Refunds are issued to the original card":    [0.1, 0.9, 0.1, 0.0],
    "Orders ship within 2 business days":         [0.0, 0.2, 0.9, 0.0],
    "Welcome! Glad to have you here":             [0.1, 0.0, 0.0, 0.9],
}

query = "I can't log into my account"
query_vec = [0.8, 0.2, 0.0, 0.2]

ranked = sorted(docs.items(), key=lambda kv: cosine(query_vec, kv[1]), reverse=True)
for text, vec in ranked:
    print(f"{cosine(query_vec, vec):.3f}  {text}")
# 0.983  Reset your password from the login page
# 0.338  Welcome! Glad to have you here
# 0.336  Refunds are issued to the original card
# 0.051  Orders ship within 2 business days
```
In a real app you would call an embedding model to get `docs` and `query_vec`,
store the document vectors in a vector database, and run the same ranking there.

## Takeaway
Embeddings turn meaning into geometry. Embed everything with one model, compare
with cosine similarity (or dot product on normalised vectors), and take the
top-scoring chunks as the most relevant results.
