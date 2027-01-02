# Managing Chat History in the Context Window

**Date:** 2027-01-02 · **Category:** AI

## What it is
An LLM has no memory between API calls. A chat app "remembers" only because it
sends the earlier messages again with every new request. All of that (system
prompt, history, retrieved documents, the new question and the reply) must fit
inside the model's **context window**, a fixed token limit. Managing chat history
means deciding which past messages to send each time.

## Why it matters
- Long chats eventually hit the limit and the request fails or gets cut.
- Every token you resend costs money and adds latency on every turn.
- Very long prompts can make answers worse: important details get buried.
- If you trim carelessly you can drop the system prompt or start the history with
  an orphaned assistant reply, which confuses the model.

## Key points
- **Reserve room for the reply.** Budget = context limit − expected output tokens.
- **Always keep the system prompt** and the newest user message.
- **Sliding window:** keep the most recent turns that fit; drop the oldest first.
- **Summarise old turns:** replace dropped messages with a short LLM-written
  summary ("User is learning Python generators; prefers short examples").
- **Pin important facts:** names, IDs and decisions the user stated go into a
  small "memory" block that is never trimmed.
- **Count tokens with the provider's tokenizer** for real budgets; a
  characters ÷ 4 estimate is fine for English prototypes but wrong for code and
  many other languages.
- **Trim on turn boundaries** so the history starts with a user message.

## Example: sliding window with a token budget
```python
def estimate_tokens(text: str) -> int:
    """Rough estimate: ~4 characters per token for English text."""
    return max(1, len(text) // 4)


def fit_history(system, history, new_user_msg, budget=120, reserve_for_reply=40):
    """Keep the system prompt and the newest turns that fit in the budget."""
    available = budget - reserve_for_reply
    available -= estimate_tokens(system["content"]) + estimate_tokens(new_user_msg)

    kept = []
    for msg in reversed(history):                 # walk newest -> oldest
        cost = estimate_tokens(msg["content"])
        if cost > available:
            break
        kept.append(msg)
        available -= cost
    kept.reverse()
    while kept and kept[0]["role"] != "user":     # start on a user turn
        kept.pop(0)

    dropped = len(history) - len(kept)
    sys_msg = dict(system)
    if dropped:
        sys_msg["content"] += f" ({dropped} older messages were trimmed.)"
    messages = [sys_msg] + kept
    messages.append({"role": "user", "content": new_user_msg})
    return messages, dropped


system = {"role": "system", "content": "You are a helpful study assistant for Python."}
history = [
    {"role": "user", "content": "What is a list comprehension? Explain with an example please."},
    {"role": "assistant", "content": "It builds a list in one line: [x * 2 for x in nums] doubles each number."},
    {"role": "user", "content": "And a generator expression?"},
    {"role": "assistant", "content": "Same syntax with round brackets: (x * 2 for x in nums). It yields lazily."},
    {"role": "user", "content": "When should I prefer the generator?"},
    {"role": "assistant", "content": "When the data is large or you only loop once, since it saves memory."},
]

messages, dropped = fit_history(system, history, "Can you show sum() with one?")
print("dropped:", dropped)
for m in messages:
    print(f"{m['role']:>9}: {m['content'][:60]}")
```
Output: the first question and answer are dropped (`dropped: 2`), the system
prompt notes the trim, and the history starts cleanly at "And a generator
expression?". In a real app you would replace that note with a summary of the
dropped turns.

## Takeaway
Treat the context window as a budget: keep the system prompt, the newest turns
and pinned facts, summarise or drop the rest, and always leave room for the answer.
