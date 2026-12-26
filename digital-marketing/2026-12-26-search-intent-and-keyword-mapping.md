# Search Intent and Keyword Mapping

**Date:** 2026-12-26 · **Category:** Digital Marketing

## What it is
**Search intent** is the goal behind a search query: what the person actually wants when
they type it. **Keyword mapping** is assigning each group of keywords to **one** page on
your site whose content matches that intent.

The four common intent types:

| Intent | The searcher wants to... | Typical words | Best page type |
|---|---|---|---|
| Informational | learn something | how, what, why, guide, ideas | Blog post, tutorial |
| Navigational | reach a specific site/page | brand name, "login" | Home, login, brand page |
| Commercial | compare before deciding | best, vs, review, alternatives | Comparison, review, listicle |
| Transactional | act now (buy, sign up) | buy, price, coupon, near me | Product, pricing, signup page |

## Why it matters
- Search engines rank pages that satisfy the intent. A product page rarely ranks for
  "how to learn python", however well optimised, because people want a guide.
- Matching intent improves conversion: a "pricing" searcher who lands on a blog post
  often leaves.
- Mapping one keyword group to one page prevents **keyword cannibalisation**, where several
  of your own pages compete for the same query and none ranks well.

## How it works
1. **Collect keywords** from a keyword research tool, Search Console queries and customer
   language (support tickets, sales calls).
2. **Check the results page (SERP)** for each important keyword. The page types already
   ranking are the strongest clue to intent: all guides → informational; all product
   pages → transactional.
3. **Group** keywords that share intent and would be answered by the same page
   ("python course price", "python course fees").
4. **Map** each group to one existing or planned URL, with a primary keyword and a few
   secondary ones.
5. **Fill the gaps**: groups with no matching page become your content plan.

## Example: a first-pass intent tagger
A quick rule-based pass to sort a long keyword list before manual SERP checks:
```python
RULES = [   # checked in order; first match wins
    ("transactional", {"buy", "price", "pricing", "coupon", "discount", "order", "near"}),
    ("commercial",    {"best", "vs", "review", "reviews", "top", "compare", "alternatives"}),
    ("informational", {"how", "what", "why", "guide", "tutorial", "meaning", "ideas"}),
]

def intent(keyword, brand_terms=("acme",)):
    w = set(keyword.lower().split())
    if w & set(brand_terms) and len(w) <= 2:
        return "navigational"
    for label, triggers in RULES:
        if w & triggers:
            return label
    return "unclear: check the SERP"

for kw in ["how to learn python", "best python course for beginners",
           "python course price", "acme login", "udemy vs coursera python", "python"]:
    print(f"{kw:<35} {intent(kw)}")
# how to learn python                 informational
# best python course for beginners    commercial
# python course price                 transactional
# acme login                          navigational
# udemy vs coursera python            commercial
# python                              unclear: check the SERP
```
Resulting map for a course site: `/blog/how-to-learn-python` (informational),
`/compare/best-python-courses` (commercial), `/courses/python#pricing` (transactional).
Broad one-word terms like "python" are mixed-intent and usually not worth targeting directly.

## Takeaway
Before writing a page, ask what the searcher wants and look at what already ranks. One
intent, one keyword group, one page.
