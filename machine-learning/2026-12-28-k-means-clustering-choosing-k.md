# K-Means Clustering and Choosing k (Elbow and Silhouette)

**Date:** 2026-12-28 · **Category:** Machine Learning

## What it is
**K-means** is an unsupervised algorithm that splits data into **k groups** (clusters)
so that points in the same group are close to each other. Each cluster is described by
its **centroid**, the average of its points. There are no labels: the algorithm only
looks at distances between feature vectors.

## Why it matters
- Customer segmentation, grouping similar documents or products, compressing colours
  in an image, and finding "types" of behaviour in logs all start with clustering.
- It is fast and simple, so it is usually the first clustering method to try.
- The hard part is not running it but choosing **k** and preparing features well.

## How it works
1. Pick k starting centroids (scikit-learn uses the smarter **k-means++** start by default).
2. **Assign** every point to its nearest centroid (Euclidean distance).
3. **Update** each centroid to the mean of the points assigned to it.
4. Repeat steps 2–3 until assignments stop changing.

What it minimises is **inertia**: the sum of squared distances from each point to its
centroid. Because the start is random, run it several times (`n_init`) and keep the best.

## Key points
- **Scale features first.** Distance-based, so a feature in rupees (0–1,00,000) will
  swamp a feature in years (0–60). Use `StandardScaler` (see the feature scaling note).
- **Inertia always falls as k grows** (k = number of points gives 0), so you can't just
  pick the k with the lowest inertia.
- **Elbow method:** plot inertia vs k and look for the bend where adding a cluster stops
  helping much.
- **Silhouette score** (−1 to 1): for each point, compares distance to its own cluster
  with distance to the nearest other cluster. Higher is better; pick the k with the peak.
- K-means assumes roughly round, similar-sized clusters. For long, curved or very
  uneven shapes, try DBSCAN or a Gaussian mixture instead.

## Example: finding k on synthetic data
```python
from sklearn.datasets import make_blobs
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
from sklearn.preprocessing import StandardScaler

X, _ = make_blobs(n_samples=600, centers=4, cluster_std=1.0, random_state=42)
X = StandardScaler().fit_transform(X)

for k in range(2, 8):
    km = KMeans(n_clusters=k, n_init=10, random_state=42).fit(X)
    sil = silhouette_score(X, km.labels_)
    print(f"k={k}  inertia={km.inertia_:7.1f}  silhouette={sil:.3f}")

best = KMeans(n_clusters=4, n_init=10, random_state=42).fit(X)
print("cluster sizes:", sorted(int((best.labels_ == c).sum()) for c in range(4)))
print("new point ->", best.predict([[0.0, 0.0]])[0])
```
Output (abridged):
```
k=3  inertia=  144.2  silhouette=0.742
k=4  inertia=   35.9  silhouette=0.795   <- elbow and silhouette peak agree
k=5  inertia=   32.4  silhouette=0.676
cluster sizes: [149, 150, 150, 151]
```
Inertia drops sharply up to k=4 and then barely moves; silhouette is highest at 4.
Both point to 4 clusters, which matches how the data was generated.

## Takeaway
Scale your features, run k-means for a range of k, and choose k where the elbow and the
silhouette peak agree. Then sanity-check the clusters by looking at their averages: a
useful segmentation is one a human can describe in a sentence.
