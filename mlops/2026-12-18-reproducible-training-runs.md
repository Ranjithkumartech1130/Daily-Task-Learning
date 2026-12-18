# Reproducible ML Training Runs

**Date:** 2026-12-18 · **Category:** MLOps

## What it is
A training run is reproducible when you (or a teammate, or CI) can run it again later and
get the same model and the same metrics. That needs four things pinned down:
**code**, **data**, **environment** (library versions) and **randomness** (seeds).

## Why it matters
- You can't trust an "improvement" of 0.5% if two identical runs already differ by 1%.
- When a production model misbehaves, you need to rebuild exactly that model to debug it.
- Audits and model registries expect you to say which data and code produced a model.

## Key points
- **Code:** record the git commit hash of every run, and don't train from uncommitted changes.
- **Data:** never point at "the latest" file. Use a fixed snapshot/version (a dated path,
  a DVC or lakeFS version, a table snapshot) and store a hash of what was actually read.
- **Environment:** pin versions (`requirements.txt` with `==`, a lock file, or a Docker
  image tag/digest). Different library versions can change defaults and results.
- **Randomness:** set seeds for Python `random`, NumPy and your framework, and pass
  `random_state` to every scikit-learn splitter and model that accepts one.
  For PyTorch: `torch.manual_seed(seed)` and, if you need bit-exact results,
  `torch.use_deterministic_algorithms(True)` (slower; some GPU ops are not deterministic).
- **Config:** keep hyperparameters in a config file or dict, not scattered in code, and
  save it with the run.
- **Log it all:** write a small metadata file per run, or use an experiment tracker
  (MLflow, Weights & Biases) that stores params, metrics, code version and artifacts.
- Exact bit-for-bit equality across different hardware is not always possible. The
  practical goal is "same results within a tiny tolerance, and every input is known".

## Example: seed, fingerprint the data, save run metadata
```python
import hashlib, json, platform, random
import numpy as np
import sklearn
from sklearn.datasets import load_breast_cancer
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

SEED = 42

def set_seeds(seed: int) -> None:
    random.seed(seed)
    np.random.seed(seed)

def data_fingerprint(X, y) -> str:
    h = hashlib.sha256()
    h.update(np.ascontiguousarray(X).tobytes())
    h.update(np.ascontiguousarray(y).tobytes())
    return h.hexdigest()[:12]

def train(seed: int) -> dict:
    set_seeds(seed)
    X, y = load_breast_cancer(return_X_y=True)
    X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.25,
                                              random_state=seed, stratify=y)
    model = RandomForestClassifier(n_estimators=200, random_state=seed)
    model.fit(X_tr, y_tr)
    return {
        "seed": seed,
        "data_sha256": data_fingerprint(X, y),
        "params": {"n_estimators": 200, "test_size": 0.25},
        "accuracy": round(model.score(X_te, y_te), 4),
        "python": platform.python_version(),
        "sklearn": sklearn.__version__,
        "numpy": np.__version__,
    }

run1, run2 = train(SEED), train(SEED)
print("identical runs:", run1 == run2)          # True
with open("run_metadata.json", "w") as f:
    json.dump(run1, f, indent=2)
```
On my run this printed `identical runs: True` with accuracy `0.958`. In a real project,
add the git commit (`git rev-parse HEAD`) to the metadata and save it next to the model file.

## Takeaway
Reproducibility = pinned code + versioned data + pinned environment + fixed seeds,
all written down per run. Make "run it twice, get the same answer" a habit before
comparing experiments.
