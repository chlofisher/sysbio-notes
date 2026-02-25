---
title: Multidimensional Scaling
tags:
    - unsupervised-learning
    - MAN
date: 2026-02-25
---

## Multidimensional scaling (MDS)

Multidimensional scaling (MDS) takes a set of pairwise distances between points (in the form of a dissimilarity matrix, $D$), and uses them to construct a configuration of $n$ points in a metric space which best preserves the pairwise distances.

i.e. MDS takes a dissimilarity matrix, $D \in \mathbb{R}^{n \times n}$, and finds the set of points in metric space $\mathbf{x}_1, \dots, \mathbf{x}_n \in X$ which minimises the [[loss-functions#Mean Square Error (MSE)|mean square error]] of the distances:

$$
\mathcal{L} = \sum_{i, j} (D_{ij} - d(\mathbf{x}_i, \mathbf{x}_j))^2
$$

In the special case where $D$ is constructed from the coordinates of an underlying set of points in Euclidean space 

$$
D_{ij} = ||\mathbf{r}_i - \mathbf{r}_j||
$$
where
$$
\mathbf{r}_1, \dots, \mathbf{r}_n \in \mathbb{R}^{d_0}
$$

and $X$ is Euclidean space with dimension $d < d_0$, then MDS is equivalent to [[pca|PCA]].

In this sense, MDS is a generalisation of PCA which only takes as input pairwise distances, and outputs points in an arbitrary (not necessarily Euclidean) target space.
