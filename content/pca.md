---
title: Principal Component Analysis
date: 2026-02-21
tags: 
    - MAN
    - statistics
    - unsupervised-learning
---

Let $\vec{x}_1, \dots, \vec{x}_n$ be a set of data points with mean $\vec{0}$.

$$
X = \begin{pmatrix}\vec{x}_1 \\ \vdots \\ \vec{x}_n\end{pmatrix}
$$

We want to find the unit vector $u$ which explains the maximum component of the variance. 

Projecting each data point along $\hat{u}$ gives:

$$
(X\hat{u})\hat{u}^T
= \begin{pmatrix}(\vec{x}_1 \cdot \hat{u})\hat{u} \\ \vdots \\ (\vec{x}_n \cdot \hat{u})\hat{u}\end{pmatrix}
= \begin{pmatrix}r_1\hat{u} \\ \vdots \\ r_n\hat{u}\end{pmatrix}
$$

we want to find the $\hat{u}$ which minimises the residual $\sum_i |\vec{x}_i - r_i \hat{u}|^2$:

$$
\begin{aligned}
\sum_i |\vec{x}_i - r_i \hat{u}|^2 &= \sum_i (\vec{x}_i - r_i \hat{u})^T(\vec{x}_i - r_i \hat{u}) \\
&= \sum_i |\vec{x}_i|^2 - 2 r_i(\vec{x}_i \cdot \hat{u}) + r_i^2 \\
&= \sum_i |\vec{x}_i|^2 - r_i^2 \\
\end{aligned}
$$

Since $|\vec{x}_i|^2$ is constant, we minimise the residual by maximising $\sum_i r_i^2 = |X\hat{u}|^2 = \hat{u}^TX^TX\hat{u}$, subject to the constraint that $|\hat{u}|^2 - 1 = 0$


We can solve this optimisation problem using the method of Lagrange multipliers.

Let $\mathcal{L} = \hat{u}^TX^TX\hat{u} - \lambda(\hat{u}^T \hat{u} - 1)$.

$$
\begin{aligned}
\nabla_{\hat{u}}\mathcal{L} = 0 \iff \nabla_{\hat{u}} \hat{u}^TX^TX\hat{u} &= \lambda\nabla_{\hat{u}} (\hat{u}^T \hat{u} - 1) \\
&= 0
\end{aligned}
$$

A constrained optimum point has $\hat{u}^T\hat{u} - 1 = 0$ and $\nabla_{\hat{u}} \hat{u}^T X^TX\hat{u} = 0$, this implies that $\nabla_{\hat{u}}\mathcal{L} = 0$ and $\partial_\lambda \mathcal{L} = 0$.


$$
\begin{aligned}
\nabla_{\hat{u}} \mathcal{L} = 2 X^TX\hat{u} - 2\lambda \hat{u} &= 0 \\
(X^TX - \lambda I)\hat{u} &= 0
\end{aligned}
$$ 

Therefore, $\hat{u}$ must be an eigenvector of $X^TX$ with eigenvalue $\lambda$.

Let $\hat{e}_1, \dots, \hat{e}_n$ be a sequence of normalised eigenvectors such that $\lambda_1 \geq \dots \geq \lambda_n$. These are the **principal components** of $X$.

$\hat{e_i}^TX^TX\hat{e_i} = \hat{e}_i^T \lambda_i \hat{e}_i = \lambda_i$, so larger eigenvalues correspond to a smaller residual when projecting along $\hat{e}_i$.

Note that the covariance matrix of $X$ is $C = \frac{1}{n-1}X^TX$, thus the principal components are eigenvectors of the covariance matrix.

Since $X^T X$ is a symmetric matrix $\left((X^T X)^T = X^T X\right)$, its eigenvectors are all perpendicular to each other, meaning they form an orthonormal basis.

Thus, to project $X$ into the PCA basis with $p$ components, take $T = XW$, where $W = \begin{pmatrix}\hat{e}_1 & \dots & \hat{e}_p\end{pmatrix}$

Choosing a smaller value of $p$ projects $X$ into a lower dimensional space, while preserving the maximal amount of variance. This effectively removes "unimportant" dimensions from the data.

Principal component $p$ explains $\lambda_p / \sum_i \lambda_i$ of the total variance.
