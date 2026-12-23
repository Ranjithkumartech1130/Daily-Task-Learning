# How Decision Trees Choose Splits: Gini Impurity and Entropy

**Date:** 2026-12-23 · **Category:** Machine Learning

## What it is
A decision tree classifies by asking a sequence of yes/no questions such as
"hours_studied <= 5.5?". At each node the training algorithm tries many candidate
questions and keeps the one that makes the child nodes as **pure** as possible, meaning
each child holds mostly one class. **Gini impurity** and **entropy** are the two common
ways to measure how mixed a node is.

## Why it matters
- It explains what `criterion="gini"` vs `criterion="entropy"` actually does in scikit-learn.
- Random forests and gradient-boosted trees are built from the same split logic, so
  understanding one tree helps you reason about the most widely used tabular models.
- It shows why trees overfit: keep splitting and every leaf eventually becomes pure,
  including leaves that only memorise noise.

## How it works
For a node where class *i* makes up a fraction *pᵢ* of the samples:
- **Gini impurity** = 1 − Σ pᵢ². Zero for a pure node; 0.5 for a 50/50 two-class node.
  Read it as "chance of mislabelling a random sample if you label it randomly by the
  node's class mix".
- **Entropy** = −Σ pᵢ log₂ pᵢ. Zero for a pure node; 1.0 bit for a 50/50 two-class node.
- A split is scored by the **weighted average** impurity of its children (weights = share
  of samples in each child). With entropy, *parent − weighted children* is called
  **information gain**; the tree picks the split with the highest gain / lowest weighted impurity.
- For a numeric feature, candidate thresholds are the midpoints between neighbouring
  sorted values.
- The two criteria pick the same split most of the time; Gini avoids the logarithm, so it
  is a bit cheaper to compute and is scikit-learn's default.
- Control overfitting with `max_depth`, `min_samples_leaf`, `min_samples_split` or
  cost-complexity pruning (`ccp_alpha`).

## Example
Pick the best threshold on "hours studied" to predict pass/fail, by hand:
```python
from collections import Counter
from math import log2

def gini(labels):
    n = len(labels)
    return 1 - sum((c / n) ** 2 for c in Counter(labels).values())

def entropy(labels):
    n = len(labels)
    return -sum((c / n) * log2(c / n) for c in Counter(labels).values())

def split_score(left, right, impurity=gini):
    n = len(left) + len(right)
    return len(left) / n * impurity(left) + len(right) / n * impurity(right)

data = [(1, "fail"), (2, "fail"), (3, "fail"), (4, "pass"), (5, "fail"),
        (6, "pass"), (7, "pass"), (8, "pass"), (9, "pass"), (10, "pass")]
labels = [y for _, y in data]
print(f"root: gini={gini(labels):.3f} entropy={entropy(labels):.3f}")

for threshold in [2.5, 3.5, 4.5, 5.5, 6.5]:
    left = [y for x, y in data if x <= threshold]
    right = [y for x, y in data if x > threshold]
    gain = entropy(labels) - split_score(left, right, entropy)
    print(f"hours <= {threshold}: weighted gini={split_score(left, right):.3f}  info gain={gain:.3f}")
```
Output:
```
root: gini=0.480 entropy=0.971
hours <= 2.5: weighted gini=0.300  info gain=0.322
hours <= 3.5: weighted gini=0.171  info gain=0.557
hours <= 4.5: weighted gini=0.317  info gain=0.256
hours <= 5.5: weighted gini=0.160  info gain=0.610
hours <= 6.5: weighted gini=0.267  info gain=0.420
```
Both criteria choose **hours <= 5.5**. scikit-learn agrees:
`DecisionTreeClassifier(max_depth=1).fit(X, y).tree_.threshold[0]` returns `5.5`.
Notice that 3.5 was close: one noisy student (4 hours, passed) nearly changed the answer,
which is exactly the kind of sensitivity that makes single trees unstable.

## Takeaway
A tree is a greedy search: at every node, try each feature and threshold, and keep the one
that drops impurity the most. Gini and entropy rarely disagree; depth limits and minimum
leaf sizes matter far more for how well the tree generalises.
