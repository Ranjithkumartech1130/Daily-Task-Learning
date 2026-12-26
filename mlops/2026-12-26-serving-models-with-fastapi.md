# Serving an ML Model as an API with FastAPI

**Date:** 2026-12-26 · **Category:** MLOps

## What it is
Wrapping a trained model in a small **HTTP service** so other apps can send features as
JSON and get predictions back. **FastAPI** is a popular Python choice because it uses
**Pydantic** models to validate request and response bodies and generates interactive API
docs (`/docs`) automatically.

## Why it matters
- A model sitting in a notebook helps nobody; an endpoint can be called by a web app, a
  batch job or another service (the "online inference" pattern from an earlier note).
- Input validation at the edge stops garbage (strings, negative sizes, missing fields)
  from reaching the model and producing silent nonsense.
- A clean API contract lets you swap the model behind it without touching the callers.

## Key points
- **Load the model once at startup**, not inside the request handler. Loading a large
  file per request adds seconds of latency.
- **Validate inputs with types and ranges** (`Field(gt=0)`). Bad requests get an automatic
  `422` with the exact field that failed.
- **Return the model version** with every prediction, so logs and bug reports can be traced
  back to the exact artifact (pairs well with an MLflow registry alias).
- **Add a `/health` endpoint** for Kubernetes probes or load balancers.
- Plain `def` handlers run in a thread pool, which suits CPU-bound `predict()` calls; use
  `async def` only when the handler awaits I/O.
- Use the same preprocessing code in training and serving (e.g. a scikit-learn
  `Pipeline` saved as one object) to avoid training-serving skew.

## Example
`pip install fastapi uvicorn scikit-learn joblib httpx`
```python
# train.py: run once to produce model.joblib
import joblib
from sklearn.datasets import load_iris
from sklearn.linear_model import LogisticRegression

X, y = load_iris(return_X_y=True)
model = LogisticRegression(max_iter=1000).fit(X, y)
joblib.dump({"model": model, "version": "iris-lr-1"}, "model.joblib")
```
```python
# app.py: start with  uvicorn app:app --port 8000
from contextlib import asynccontextmanager
import joblib
from fastapi import FastAPI
from pydantic import BaseModel, Field

CLASSES = ["setosa", "versicolor", "virginica"]
state = {}

@asynccontextmanager
async def lifespan(app: FastAPI):
    state.update(joblib.load("model.joblib"))   # load once at startup
    yield
    state.clear()

app = FastAPI(lifespan=lifespan)

class Flower(BaseModel):
    sepal_length: float = Field(gt=0, lt=20)
    sepal_width: float = Field(gt=0, lt=20)
    petal_length: float = Field(gt=0, lt=20)
    petal_width: float = Field(gt=0, lt=20)

class Prediction(BaseModel):
    label: str
    probability: float
    model_version: str

@app.get("/health")
def health():
    return {"status": "ok", "model_loaded": "model" in state}

@app.post("/predict", response_model=Prediction)
def predict(f: Flower):
    row = [[f.sepal_length, f.sepal_width, f.petal_length, f.petal_width]]
    probs = state["model"].predict_proba(row)[0]
    best = int(probs.argmax())
    return Prediction(label=CLASSES[best], probability=round(float(probs[best]), 3),
                      model_version=state["version"])
```
Testing without starting a server:
```python
from fastapi.testclient import TestClient
from app import app

with TestClient(app) as client:          # "with" runs the lifespan (loads the model)
    r = client.post("/predict", json={"sepal_length": 6.7, "sepal_width": 3.0,
                                      "petal_length": 5.2, "petal_width": 2.3})
    print(r.status_code, r.json())
    # 200 {'label': 'virginica', 'probability': 0.92, 'model_version': 'iris-lr-1'}
    bad = client.post("/predict", json={"sepal_length": "big", "sepal_width": 3.0,
                                        "petal_length": 5.2, "petal_width": -1})
    print(bad.status_code)               # 422: sepal_length and petal_width rejected
```

## Takeaway
Load once, validate every input, return the model version and expose a health check.
Those four habits turn a pickled model into a service you can deploy and debug.
