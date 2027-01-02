# Chunking Strategies for RAG

**Date:** 2026-12-17 · **Category:** AI

## What it is
In Retrieval-Augmented Generation, documents are split into smaller pieces
(**chunks**) before being embedded and stored in a vector database. At question
time, the most similar chunks are retrieved and given to the LLM as context.
How you split the text is called the **chunking strategy**.

## Why it matters
Retrieval can only return what is inside a chunk. Chunks that are too large mix many
topics, so their embedding becomes vague and they waste the context window. Chunks
that are too small lose meaning ("It must be unused" — what is "it"?). Chunking is
often the cheapest way to improve a weak RAG system before touching the model.

## Key points
- **Fixed-size chunks:** split every N tokens/words. Simple, but can cut sentences in half.
- **Sentence or paragraph-aware chunks:** pack whole sentences/paragraphs up to a size
  limit. A good default for prose.
- **Structure-aware chunks:** split on document structure: Markdown headings, HTML
  sections, code functions, table rows. Best for docs, wikis and code.
- **Overlap:** repeat a little text (e.g. the last sentence) at the start of the next
  chunk so facts on a boundary are not lost. Too much overlap = duplicate results.
- **Metadata:** store source, section title, page and date with each chunk. Use it for
  filtering, citations, and prepend the section title to the chunk text so the
  embedding knows the context.
- **Measure it:** build a small set of real questions with known answer passages
  and check whether the right chunk shows up in the top-k results when you change
  chunk size or strategy.

## Example: sentence-aware chunker with overlap
```python
import re


def chunk_text(text, max_words=60, overlap_sentences=1):
    """Pack whole sentences into chunks of at most ~max_words words and
    repeat the last sentence(s) of each chunk at the start of the next one."""
    sentences = re.split(r"(?<=[.!?])\s+", text.strip())
    chunks, current = [], []
    for sentence in sentences:
        size = sum(len(s.split()) for s in current)
        if current and size + len(sentence.split()) > max_words:
            chunks.append(" ".join(current))
            current = current[-overlap_sentences:]   # carry overlap forward
        current.append(sentence)
    if current:
        chunks.append(" ".join(current))
    return chunks


def add_metadata(chunks, source, section):
    return [
        {"id": f"{source}#{i}", "source": source, "section": section, "text": c}
        for i, c in enumerate(chunks)
    ]


doc = (
    "Our refund policy allows returns within 30 days of delivery. "
    "Items must be unused and in the original packaging. "
    "Digital products such as e-books cannot be refunded once downloaded. "
    "To start a return, open the Orders page and click Request Return. "
    "You will receive a prepaid shipping label by email within one business day. "
    "Refunds are issued to the original payment method. "
    "Card refunds usually appear in 5 to 7 business days. "
    "If you paid with store credit, the credit is restored immediately. "
    "Contact support if your refund has not arrived after 10 business days."
)

for c in add_metadata(chunk_text(doc, max_words=40, overlap_sentences=1),
                      source="help/refunds.md", section="Refunds"):
    print(c["id"], f"({len(c['text'].split())} words):", c["text"][:70], "...")
```
This produces 4 chunks of about 29–35 words. Each chunk starts with the last
sentence of the previous one, and every chunk keeps its source and section for
citations.

## Further example: heading-aware chunks for Markdown docs
For wikis and docs, splitting on headings usually beats a word count: each
section is already one topic. Prepending the heading path ("Deploy Guide >
Production > Rollback") gives the embedding context that the section body alone
lacks.
```python
import re


def chunk_markdown(md: str, source: str):
    """One chunk per section; the heading path is prepended to the text."""
    chunks, path, lines = [], [], []

    def flush():
        body = "\n".join(lines).strip()
        if body:
            title = " > ".join(path)
            chunks.append({"source": source, "section": title,
                           "text": f"{title}\n{body}"})
        lines.clear()

    for line in md.splitlines():
        m = re.match(r"^(#{1,6})\s+(.*)", line)
        if m:
            flush()
            level = len(m.group(1))
            path[:] = path[:level - 1] + [m.group(2).strip()]
        else:
            lines.append(line)
    flush()
    return chunks


doc = """# Deploy Guide
Read this before your first release.

## Staging
Push to the `staging` branch. CI deploys it in about 5 minutes.

## Production
### Approvals
Two reviewers must approve the release PR.
### Rollback
Run `make rollback VERSION=<previous>` and post in #releases.
"""

for c in chunk_markdown(doc, "docs/deploy.md"):
    print(repr(c["section"]), "->", c["text"].splitlines()[1])
```
Output:
```
'Deploy Guide' -> Read this before your first release.
'Deploy Guide > Staging' -> Push to the `staging` branch. CI deploys it in about 5 minutes.
'Deploy Guide > Production > Approvals' -> Two reviewers must approve the release PR.
'Deploy Guide > Production > Rollback' -> Run `make rollback VERSION=<previous>` and post in #releases.
```
The empty "Production" section produces no chunk, and a question like "how do I
roll back?" now matches a chunk that says both "Production" and "Rollback". Two
things to add for real docs: skip `#` lines inside fenced code blocks (they are
comments, not headings), and pass very long sections through the sentence-aware
chunker above.

## Takeaway
Split along the document's natural boundaries, keep chunks focused on one idea,
add a small overlap and useful metadata, and test retrieval quality with real
questions instead of guessing the chunk size.
