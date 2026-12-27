# Versioning Data and Pipelines with DVC

**Date:** 2026-12-27 · **Category:** MLOps

## What it is
DVC (Data Version Control) is an open-source command-line tool that works alongside Git.
Git keeps your code; DVC keeps large files such as datasets and models. Instead of
committing a 2 GB CSV, DVC stores the file in a cache and remote storage (S3, GCS, Azure,
SSH or a plain folder) and you commit a tiny `.dvc` pointer file that holds its hash.

DVC can also describe a pipeline in `dvc.yaml`, so `dvc repro` reruns only the steps
whose inputs changed.

## Why it matters
- "Which data was this model trained on?" gets a real answer: the Git commit points to
  exact data hashes.
- Teammates get the same files with `git pull` + `dvc pull` instead of passing links around.
- Going back to an old experiment means checking out the old commit, data included.
- Pipelines skip unchanged steps, which saves time on long preprocessing jobs.

## Key points
- `dvc add <file>` hashes the file, moves it into `.dvc/cache`, writes `<file>.dvc` and
  adds the real file to `.gitignore`. You commit the `.dvc` file, not the data.
- `dvc remote add -d <name> <url>` sets the default remote; `dvc push` / `dvc pull`
  move data to and from it. Cloud remotes need an extra package, e.g. `pip install "dvc[s3]"`.
- `dvc checkout` makes the workspace data match the `.dvc` files of the current Git commit.
- In `dvc.yaml`, each stage lists `cmd`, `deps`, `params` and `outs`. DVC records the
  hashes it saw in `dvc.lock`; commit that file too.
- `dvc params diff` and `dvc metrics diff` compare the workspace with the last commit.

## Example
Tested with DVC 3.x and a local folder as the remote:
```bash
pip install dvc
git init && dvc init && git commit -m "Init DVC"

# 1. Track a dataset
dvc add data/raw/sales.csv
git add data/raw/sales.csv.dvc data/raw/.gitignore
git commit -m "Track sales data v1"

# 2. Configure storage and upload
dvc remote add -d storage /mnt/shared/dvc-store   # or s3://my-bucket/dvc-store
git add .dvc/config && git commit -m "Add DVC remote"
dvc push
```
The pointer file is small and readable:
```yaml
outs:
- md5: fafdfb5545c752cfdc81fe6928a60a9b
  size: 16
  hash: md5
  path: sales.csv
```
A one-stage pipeline in `dvc.yaml`, with the learning rate read from `params.yaml`:
```yaml
stages:
  train:
    cmd: python src/train.py data/raw/sales.csv
    deps:
      - src/train.py
      - data/raw/sales.csv
    params:
      - train.lr
    metrics:
      - metrics.json:
          cache: false
```
```bash
dvc repro            # runs the stage, writes dvc.lock
dvc repro            # "Stage 'train' didn't change, skipping"
# edit params.yaml: lr 0.01 -> 0.05
dvc params diff      # shows train.lr 0.01 -> 0.05
dvc repro && dvc metrics diff

# Go back to an older version, data included
git checkout <old-commit>
dvc checkout
```

## Takeaway
Commit code and `.dvc` / `dvc.lock` files to Git, push the data itself with `dvc push`,
and every model becomes traceable to the exact data and parameters that produced it.
