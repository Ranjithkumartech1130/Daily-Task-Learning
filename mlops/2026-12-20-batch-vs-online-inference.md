# Batch vs. Online Inference

**Date:** 2026-12-20 · **Category:** MLOps

## What it is
There are two main ways to get predictions out of a trained model:
- **Batch (offline) inference:** score many rows on a schedule (for example every night)
  and store the results in a table. Apps read the pre-computed scores later.
- **Online (real-time) inference:** run the model behind an API and predict for one
  request at a time, as the request arrives.

## Why it matters
This choice shapes the whole system: infrastructure, cost, latency, monitoring and how
fresh the features are. Many teams build a real-time API when a nightly job would have
been simpler, cheaper and easier to debug.

## Key points
| | Batch | Online |
|---|---|---|
| Latency needed | Minutes to hours is fine | Milliseconds to ~1 second |
| Input | Known set of entities (all users, all products) | Whatever arrives in the request |
| Infra | Scheduled job (cron, Airflow, Spark) | Always-on service, autoscaling, load balancer |
| Freshness | As old as the last run | Uses the latest data |
| Failure impact | Re-run the job | Users see errors or slow pages |

- **Choose batch** for churn scores, weekly recommendations emails, lead scoring, demand
  forecasts: anything where yesterday's answer is good enough.
- **Choose online** when the input only exists at request time: fraud checks on a
  payment, search ranking for a typed query, chatbot replies.
- **Hybrid** is common: pre-compute heavy features in batch, then combine them with live
  request data in a lightweight online model.
- Both paths must use the *same* preprocessing. Saving the whole scikit-learn `Pipeline`
  (scaler + model) as one artifact avoids training–serving skew.
- Online services should load the model once at startup, not per request.

## Example
Train once and save the full pipeline:
```python
# train.py
import joblib
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = make_classification(n_samples=5_000, n_features=4, random_state=0)
pipe = make_pipeline(StandardScaler(), LogisticRegression()).fit(X, y)
joblib.dump(pipe, "model.joblib")
```
**Batch:** score a large CSV in chunks so memory stays bounded.
```python
# batch_score.py  (run nightly from cron or Airflow)
import joblib
import pandas as pd

FEATURES = ["f0", "f1", "f2", "f3"]
model = joblib.load("model.joblib")

out = []
for chunk in pd.read_csv("customers.csv", chunksize=50_000):
    chunk["score"] = model.predict_proba(chunk[FEATURES].to_numpy())[:, 1]
    out.append(chunk[["customer_id", "score"]])

pd.concat(out).to_csv("scores.csv", index=False)   # in practice: write to a DB table
```
**Online:** the same artifact behind a FastAPI endpoint (`uvicorn serve:app`).
```python
# serve.py
import joblib
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()
model = joblib.load("model.joblib")          # loaded once at startup

class Features(BaseModel):
    f0: float
    f1: float
    f2: float
    f3: float

@app.post("/predict")
def predict(x: Features) -> dict:
    row = [[x.f0, x.f1, x.f2, x.f3]]
    return {"score": float(model.predict_proba(row)[0, 1])}
```
I tested both: the batch job scored 120,000 rows into `scores.csv`, and a POST to
`/predict` with four feature values returned `{"score": 0.74...}`.

## Takeaway
Start with batch unless the input truly only exists at request time. Whichever you pick,
ship preprocessing and model as one artifact so both paths compute features the same way.
