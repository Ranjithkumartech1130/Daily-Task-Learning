# Retrieval-Augmented Generation (RAG)

**Date:** 2026-12-13 · **Category:** AI

## What it is
RAG gives a language model relevant documents at question time, so it answers from
your data instead of only from what it memorised during training.

## Why it matters
- Cuts hallucinations: the model can quote the source instead of guessing.
- Knowledge stays fresh: update the documents, not the model.
- Cheaper than fine-tuning for "answer questions about our docs" use cases.

## How it works
1. **Chunk** the documents (e.g. 300–800 tokens, with a small overlap).
2. **Embed** each chunk into a vector with an embedding model.
3. **Store** the vectors in a vector index (FAISS, pgvector, Qdrant, Chroma…).
4. At query time, **embed the question** and fetch the top-k most similar chunks.
5. **Prompt** the LLM with the question plus those chunks, and ask it to cite them.

## Example (minimal, Python)
```python
from sentence_transformers import SentenceTransformer
import numpy as np

docs = ["Docker images are built from a Dockerfile.",
        "Kubernetes schedules containers onto nodes.",
        "UTM tags track campaign traffic in analytics."]

model = SentenceTransformer("all-MiniLM-L6-v2")
doc_vecs = model.encode(docs, normalize_embeddings=True)

def retrieve(question, k=2):
    q = model.encode([question], normalize_embeddings=True)[0]
    scores = doc_vecs @ q                     # cosine similarity
    return [docs[i] for i in np.argsort(-scores)[:k]]

context = "\n".join(retrieve("How are containers placed on machines?"))
prompt = f"Answer using only this context:\n{context}\n\nQ: How are containers placed on machines?"
```

## Common pitfalls
- Chunks too large → irrelevant text crowds the prompt; too small → context is lost.
- Pure vector search misses exact keywords (IDs, error codes). **Hybrid search**
  (BM25 + vectors) and a **re-ranker** usually help.
- No evaluation set. Keep 20–50 real questions with known answers and measure.

## Practice questions
1. Your company's leave policy changed last week. Why is RAG a better fit than
   fine-tuning for keeping the HR chatbot correct?
2. In the example, why are the embeddings created with `normalize_embeddings=True`
   before using `doc_vecs @ q`?
3. Users search for error code `E1042` and the bot returns unrelated chunks. What is the
   likely cause, and what would you add?
4. The bot answers confidently but wrongly, and the right chunk was in the top-k. Is
   this a retrieval problem or a generation problem, and what would you try?

<details>
<summary>Answers</summary>

1. With RAG you only re-index the updated document and answers change right away.
   Fine-tuning would need a new training run for every policy change and still can't
   point to the source it used.
2. For unit-length vectors the dot product equals cosine similarity, so one fast matrix
   multiply scores every chunk.
3. Dense embeddings capture meaning, not exact tokens, so rare IDs and codes are often
   missed. Add keyword search (BM25) as hybrid search, and possibly a re-ranker.
4. Generation: retrieval found the right text. Put the best chunks first, cut noisy
   chunks, tell the model to answer only from the context and to cite the chunk, and
   say "I don't know" when the context doesn't contain the answer.
</details>

## Takeaway
RAG = search engine + LLM. Most quality gains come from better retrieval, not a bigger model.
