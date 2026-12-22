# Model Registry and Aliases with MLflow

**Date:** 2026-12-22 · **Category:** MLOps

## What it is
A **model registry** is a central catalog of trained models. Each registered model has
numbered **versions**, and each version links back to the run that produced it (code,
params, metrics, artifacts). In MLflow you point named **aliases** such as `champion` or
`challenger` at specific versions, and serving code loads the model by alias.

## Why it matters
Without a registry, "which model is in production?" is answered by a file name in a
bucket or someone's memory. With one, promotion and rollback are a single, logged action,
and the serving code never needs a hard-coded version number.

## Key points
- **Versions are immutable.** Registering the same name again creates version 2, 3, ...
- **Aliases are movable pointers.** One alias points at exactly one version at a time.
  Moving `champion` from v1 to v2 is a promotion; moving it back is a rollback.
- **Load by URI:** `models:/<name>@<alias>` (or `models:/<name>/<version>` for a fixed
  version).
- **Stages are deprecated.** The older fixed stages (Staging / Production / Archived)
  were deprecated in MLflow 2.9 in favour of aliases and tags. New projects should use
  aliases.
- **Tags** hold extra metadata (`validation_status=passed`, owner, dataset version).
- The registry needs a database-backed tracking store (for example SQLite or Postgres
  behind an MLflow server), not just a local folder.
- Typical flow: train → register → automatic checks set tags → move `challenger` →
  shadow or canary test → move `champion`.

## Example
```python
import mlflow
from mlflow import MlflowClient
from sklearn.datasets import load_iris
from sklearn.linear_model import LogisticRegression

mlflow.set_tracking_uri("sqlite:///mlflow.db")
X, y = load_iris(return_X_y=True)
NAME = "iris-classifier"

for c in (0.1, 1.0):                      # register two versions
    with mlflow.start_run():
        model = LogisticRegression(C=c, max_iter=500).fit(X, y)
        mlflow.log_param("C", c)
        mlflow.log_metric("train_acc", model.score(X, y))
        mlflow.sklearn.log_model(model, name="model", registered_model_name=NAME)

client = MlflowClient()
client.set_registered_model_alias(NAME, "champion", version=1)
client.set_registered_model_alias(NAME, "challenger", version=2)

champ = mlflow.pyfunc.load_model(f"models:/{NAME}@champion")   # no version in code
print("champion predicts:", champ.predict(X[:3]))

client.set_registered_model_alias(NAME, "champion", version=2)  # promote
print("champion is now version", client.get_model_version_by_alias(NAME, "champion").version)
```
Output (tested with MLflow 3.19):
```
Created version '1' of model 'iris-classifier'.
Created version '2' of model 'iris-classifier'.
champion predicts: [0 0 0]
champion is now version 2
```

## Takeaway
Register every candidate model, load production by alias (`models:/name@champion`), and
promote or roll back by moving the alias instead of editing and redeploying code.
