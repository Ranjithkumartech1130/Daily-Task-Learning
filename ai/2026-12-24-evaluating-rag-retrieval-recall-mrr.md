# Evaluating RAG Retrieval: Recall@k and MRR

**Date:** 2026-12-24 · **Category:** AI

## What it is
A RAG system has two parts that can fail: the **retriever** (did we fetch the right
chunks?) and the **generator** (did the LLM use them well?). Retrieval metrics score only
the first part. You build a small test set of questions, mark which document or chunk IDs
actually answer each one, and check how well the retriever's ranked list matches.

## Why it matters
If the right chunk never reaches the prompt, no prompt tweak or bigger model will fix the
answer. Measuring retrieval separately tells you where to spend effort: chunk size,
embedding model, hybrid search or a reranker. It also gives you a number to compare before
and after every change, instead of eyeballing a few answers.

## Key points
- **Build a golden set.** 30–100 real user questions is enough to start. For each, record
  the IDs of the chunks that contain the answer. Keep it in version control.
- **Recall@k**: of the relevant chunks, what fraction appear in the top `k` results?
  Pick `k` equal to how many chunks you actually put in the prompt.
- **Reciprocal rank (RR)**: `1 / rank` of the first relevant result (0 if none).
  **MRR** is the average over all questions. It rewards putting a good chunk first.
- **Precision@k** (relevant results / k) matters when the context window is tight and
  noise confuses the model.
- **Look at the zeros.** Questions with recall 0 are the most useful: they usually reveal
  missing documents, bad chunk boundaries or vocabulary mismatch (a case for keyword search).
- **Evaluate generation separately** afterwards: faithfulness to the retrieved text and
  answer correctness, judged by people or a carefully checked LLM grader.

## Example
```python
def recall_at_k(retrieved, relevant, k):
    hits = set(retrieved[:k]) & relevant
    return len(hits) / len(relevant)

def reciprocal_rank(retrieved, relevant):
    for rank, doc_id in enumerate(retrieved, start=1):
        if doc_id in relevant:
            return 1 / rank
    return 0.0

# question -> (ids returned by the retriever, ids a human marked relevant)
eval_set = {
    "refund window?":     (["d7", "d2", "d9", "d4"], {"d2"}),
    "reset password":     (["d1", "d5", "d3", "d8"], {"d1", "d3"}),
    "change billing day": (["d6", "d4", "d7", "d2"], {"d11"}),
}

k = 3
recalls, rrs = [], []
for q, (retrieved, relevant) in eval_set.items():
    r, rr = recall_at_k(retrieved, relevant, k), reciprocal_rank(retrieved, relevant)
    recalls.append(r); rrs.append(rr)
    print(f"{q:20} recall@{k}={r:.2f}  RR={rr:.2f}")

print(f"mean recall@{k} = {sum(recalls)/len(recalls):.2f}")
print(f"MRR            = {sum(rrs)/len(rrs):.2f}")
```
Output:
```
refund window?       recall@3=1.00  RR=0.50
reset password       recall@3=1.00  RR=1.00
change billing day   recall@3=0.00  RR=0.00
mean recall@3 = 0.67
MRR            = 0.50
```
The "change billing day" question fails completely: the next step is to check whether
`d11` was chunked badly or uses different words than the question.

## Takeaway
Score the retriever on its own with a small labelled question set. Recall@k tells you if
the answer reaches the prompt; MRR tells you if it is near the top. Fix retrieval first.
