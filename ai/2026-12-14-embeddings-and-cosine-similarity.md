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

## Further example: normalise once, then search with one matrix multiply
With NumPy you can normalise every vector to length 1 up front. After that, the cosine
scores for many queries against many documents are a single matrix product. The
second part shows why skipping normalisation with a plain dot product goes wrong.
```python
import numpy as np

docs = ["Reset your password from the login page",
        "Refunds are issued to the original card",
        "Orders ship within 2 business days",
        "Welcome! Glad to have you here"]
D = np.array([[0.9, 0.1, 0.0, 0.1],
              [0.1, 0.9, 0.1, 0.0],
              [0.0, 0.2, 0.9, 0.0],
              [0.1, 0.0, 0.0, 0.9]])
queries = np.array([[0.8, 0.2, 0.0, 0.2],     # "I can't log into my account"
                    [0.0, 0.7, 0.3, 0.0]])    # "Where is my money back?"

def normalise(m):
    return m / np.linalg.norm(m, axis=1, keepdims=True)

Dn, Qn = normalise(D), normalise(queries)
scores = Qn @ Dn.T                     # (2 queries x 4 docs) cosine scores in one step
top2 = np.argsort(-scores, axis=1)[:, :2]

for qi, row in enumerate(top2):
    print(f"query {qi}:", [(docs[j][:22], round(float(scores[qi, j]), 3)) for j in row])
# query 0: [('Reset your password fr', 0.983), ('Welcome! Glad to have ', 0.338)]
# query 1: [('Refunds are issued to ', 0.951), ('Orders ship within 2 b', 0.584)]

# the trap: raw dot product on unnormalised vectors favours long vectors
long_doc = np.array([3.0, 3.0, 3.0, 3.0])   # vague text, large magnitude
print(round(float(queries[0] @ long_doc), 3), "vs", round(float(queries[0] @ D[0]), 3))
# 3.6 vs 0.76    -> the vague vector "wins" on raw dot product
print(round(float(Qn[0] @ normalise(long_doc[None])[0]), 3), "vs", round(float(scores[0, 0]), 3))
# 0.707 vs 0.983 -> after normalising, the password document correctly wins
```
Normalise when you store document vectors and when you embed each query; then dot
product and cosine similarity give the same ranking, and the fast path is safe.
