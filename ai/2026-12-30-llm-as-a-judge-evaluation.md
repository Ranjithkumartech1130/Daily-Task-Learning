# LLM-as-a-Judge: Grading LLM Outputs with Another LLM

**Date:** 2026-12-30 · **Category:** AI

## What it is
**LLM-as-a-judge** means using a language model to score or compare the outputs of
another LLM system: "Is this answer correct given the reference?", "Which of these two
summaries is better?". The judge gets a clear rubric and returns a structured verdict
that code can aggregate across hundreds of test cases.

## Why it matters
- Exact-match metrics fail for free text: "within 30 days" and "you have a month" are
  both right. Human review is accurate but slow and expensive.
- A judge lets you re-run an evaluation set after every prompt, model or retrieval
  change and catch regressions before users do.
- It only helps if you **check the judge itself** against human labels.

## Key points
- **Two common setups**:
  - *Pointwise*: grade one answer against a rubric (pass/fail or a 1-5 scale).
  - *Pairwise*: show answers A and B and ask which is better; good for comparing two
    prompt versions.
- **Make criteria small and binary.** "Correct", "complete", "grounded" as 0/1 are
  easier to judge consistently than a vague 1-10 "quality" score.
- **Give the judge a reference** (facts, a gold answer or the retrieved context)
  whenever you have one. Judging truth without a reference is much less reliable.
- **Ask for reasoning before the score** and for JSON output, then validate it in code.
- **Known biases** (reported in research on LLM judges):
  - *Position bias*: preferring whichever answer is shown first. Run pairwise
    comparisons twice with the order swapped and only count consistent wins.
  - *Verbosity bias*: preferring longer answers. Say in the rubric that length is not
    a quality signal.
  - *Self-preference*: a model may rate its own style higher. Where possible, use a
    different model as the judge.
- **Calibrate**: label 50-100 examples yourself, run the judge on them and measure
  agreement. Cohen's kappa corrects for agreement that happens by chance.

## Example: a rubric prompt, a strict parser and an agreement check
```python
import json

JUDGE_PROMPT = """You are grading an answer from a customer-support bot.

Question: {question}
Reference facts: {reference}
Answer to grade: {answer}

Score each criterion as 1 (pass) or 0 (fail):
- correct: no statement contradicts the reference facts
- complete: it answers every part of the question
- grounded: it adds no facts that are not in the reference

Reply with JSON only, for example:
{{"reasoning": "...", "correct": 1, "complete": 0, "grounded": 1}}"""

def parse_verdict(raw: str) -> dict:
    data = json.loads(raw)
    for key in ("correct", "complete", "grounded"):
        if data.get(key) not in (0, 1):
            raise ValueError(f"bad or missing score for {key!r}")
    return data

def cohens_kappa(a: list[int], b: list[int]) -> float:
    n = len(a)
    observed = sum(x == y for x, y in zip(a, b)) / n
    p_a1, p_b1 = sum(a) / n, sum(b) / n
    expected = p_a1 * p_b1 + (1 - p_a1) * (1 - p_b1)
    return (observed - expected) / (1 - expected)

prompt = JUDGE_PROMPT.format(question="Can I return shoes after 40 days?",
                             reference="Returns accepted within 30 days.",
                             answer="Yes, you have 60 days to return them.")
# send `prompt` to the judge model; suppose it replies with:
raw = '{"reasoning": "Says 60 days; policy is 30.", "correct": 0, "complete": 1, "grounded": 0}'
print(parse_verdict(raw)["correct"])          # 0

# 'correct' labels on 12 answers: one human reviewer vs. the judge
human = [1, 1, 0, 1, 0, 1, 1, 0, 1, 1, 0, 1]
judge = [1, 1, 0, 1, 1, 1, 1, 0, 1, 1, 1, 1]
agree = sum(h == j for h, j in zip(human, judge)) / len(human)
print(f"raw agreement {agree:.2f}, kappa {cohens_kappa(human, judge):.2f}")
# raw agreement 0.83, kappa 0.57
```
83% agreement sounds good, but kappa 0.57 shows a problem: both disagreements are the
judge passing answers the human failed. That judge is too lenient, so the rubric
(or the reference it sees) needs work before you trust its pass rate.

## Takeaway
An LLM judge is a measuring tool, and measuring tools need calibration. Use small
binary criteria, give it a reference, swap orders in pairwise tests, validate its JSON
and compare it against your own labels before letting it gate a release.
