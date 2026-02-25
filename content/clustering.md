---
title: Clustering Algorithms
date: "2026-02-21"
tags:
    - MAN
    - unsupervised-learning
    - machine-learning
---

Clustering algorithms take a set of points ($\mathbf{x}_1, \dots, \mathbf{x}_n$) and sorts them into subsets (clusters), such that points within a cluster are more similar to each other (by some measure) than they are to points in other clusters.

A clustering algorithm is defined on a metric space, $X$, that is a set with a distance function, $d: X^2 \mapsto \mathbb{R}$ which satisfies the following:

- $d(\mathbf{x},\mathbf{y}) > 0$ if $\mathbf{x} \neq \mathbf{y}$
- $d(\mathbf{x},\mathbf{x}) = 0$
- $d(\mathbf{x},\mathbf{y}) = d(\mathbf{y},\mathbf{x})$
- $d(\mathbf{x},\mathbf{y}) + d(\mathbf{y}, \mathbf{z}) \geq d(\mathbf{x}, \mathbf{z})$ (the triangle inequality)

A common distance function is the Euclidean distance ($L^2$ distance) over $\mathbb{R}^k$:

$$
d(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{i=1}^k (x_i - y_i)^2} = ||\mathbf{x} - \mathbf{y}||
$$

or the more general $L^p$ distance:

$$
d(\mathbf{x}, \mathbf{y}) = \left({\sum_{i=1}^k |x_i - y_i|^p}\right)^{1/p} = ||\mathbf{x} - \mathbf{y}||_p
$$

## $k$-means

The $k$-means algorithm finds a set of $k$ centres in $X$, $\mathbf{c}_1, \dots, \mathbf{c}_k$, which minimise the [[loss-functions|loss function]] 

$$
\mathcal{L} = \sum_{i=1}^n \min_j ||\mathbf{x}_i - \mathbf{c}_j||^2
$$

Essentially, we want to minimise the sum of square distances from each point to its closest centre. 

The standard algorithm for doing so is as follows:

```python
import torch
import numpy as np
from matplotlib import pyplot as plt

# Initialise some data for clustering.
X = np.vstack(
    (
        np.random.multivariate_normal([5, 3], [[1.0, 0.5], [0.5, 1.0]], 100),
        np.random.multivariate_normal([0, -4], [[1.7, 0.3], [0.3, 1.7]], 150),
        np.random.multivariate_normal([-2, 1], [[0.8, 0.1], [0.1, 0.8]], 80),
        np.random.multivariate_normal([0, 0], [[5.0, 0.0], [0.0, 5.0]], 80),
    )
)
X = torch.tensor(X)

k = 3

# Initialise a random set of centres by picking k random data points
C = X[np.random.choice(X.shape[0], k, replace=False)]

colours = np.array(["tab:blue", "tab:orange", "tab:green"])

# Repeat for 5 iterations
n = 5
for _ in range(n):
    # Calculate the distance matrix between X and C
    distance = torch.cdist(X, C)

    # Find the closest centre to each point in X
    closest_centres = torch.argmin(distance, dim=1)

    plt.scatter(X[:, 0], X[:, 1], c=colours[closest_centres])
    plt.scatter(C[:, 0], C[:, 1], c="black", marker="x")
    plt.show()

    # Replace each centre with the centroid of the points assigned to it
    for i in range(k):
        C[i] = torch.mean(X[closest_centres == i], dim=0)
```

![[kmeans.gif|500]]

Not all data can be effectively clustered by $k$-means...

![[kmeans-rings.png|400]]

...however a coordinate transformation can often help!

![[kmeans-rings-polar.png|400]]

## $k$-medioids

The $k$-means algorithm assumes that $d$ is $L^2$ distance; the $k$-medioids algorithm allows for clustering using an arbitrary distance metric, with the drawback that the centers of each cluster must itself be a data point.

## DBSCAN

Density-Based Spatial Clustering of Applications with Noise[^1] classifies points as follows:

- $p$ is a **core point** if there are at least $k$ points $q$ such that $d(p,q) \leq \epsilon$.
- A point $q$ is **directly reachable** from a point $q$ if $p$ is a core point and $d(p,q) \leq \epsilon$ (note that this is not a symmetric relation).
- A point $q$ is **reachable** from $p$ if there is a path $p_1, \dots, p_n$ where $p_1 = p$ and $p_n = q$ connecting $p$ and $q$, such that $p_{i+1}$ is directly reachable from $p_i$. This means that all points along the path must be core points, except $p$ and $q$.
- If a point is not reachable from any other point, it is a **noise point**.
- Two points are **density connected** if there exists a point $r$ such that both $p$ and $q$ are reachable from $r$.
- A **cluster** is a set of points, $C$, such that all pairs of points $p, q \in C$ are density connected, and if $r$ is density connected to $p \in C$ then $r \in C$.

The DBSCAN algorithm uses a depth-first search to find clusters of density-connected points.

[^1]: This is a stupid name.


## Agglomerative hierarchical clustering

Agglomerative hierarchical clustering works by recursively merging clusters based on a between-cluster dissimilarity metric, until only one cluster remains. Rather than returning a single mapping of each point to a cluster, hierarchical clustering methods give a tree, where each cluster can be recursively subdivided down to the level of individual points.

![[rnaseq-hierarchical-clustering.png]]
