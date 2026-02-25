---
title: Least Squares Regression
tags:
    - MAN
    - statistics
    - linear-algebra
    - supervised-learning
date: "2026-02-21"
---

Given a set of values of an independent variable $x_1, \dots, x_n$ and dependent variable $y_1, \dots y_n$, least squares regression finds the linear equation relating $x$ and $y$ which minimises the [[loss-functions|loss function]]:

$$
\mathcal{L} = \sum_{i=1}^n (y_i - \tilde{y}_i)^2
$$
where $\tilde{y}$ is the approximation of $y$.

Let $\vec{x}_i = \begin{pmatrix}1 \\ x_i\end{pmatrix},~~\tilde{y}_i = \vec{w}^T\vec{x}_i$.

i.e., $\tilde{y}_i = w_1 + w_2 x_i$

$$
\begin{aligned}
\mathcal{L} &= \sum (y_i - \tilde{y}_i)^2 \\
&= \sum (y_n - \vec{w}^T\vec{x}_i)^2 \\
\end{aligned}
$$

Let 

$X = \begin{pmatrix}\vec{x}_1^T \\ \vdots \\ \vec{x}_n^T\end{pmatrix}
= \begin{pmatrix}1 & x_1 \\ \vdots & \vdots \\ 1 & x_n\end{pmatrix}$

$\vec{y} = \begin{pmatrix}y_1 \\ \vdots \\ y_n \end{pmatrix}$

$(X\vec{w})_i = \tilde{y}_i$

$$
\begin{aligned}
\mathcal{L} &= |\vec{y} - X\vec{w}|^2 \\
&= (\vec{y} - X\vec{w})^T(\vec{y} - X \vec{w}) \\
&= \left(\vec{y}^T - (X\vec{w})^T\right)(\vec{y} - X \vec{w}) \\
&= \vec{y}^T\vec{y} + (X\vec{w})^T(X\vec{w}) - (X\vec{w})^T\vec{y} - \vec{y}^T(X\vec{w}) \\
&= |\vec{y}|^2 + \vec{w}^TX^TX\vec{w} - \vec{w}^TX^T\vec{y} - \vec{y}^TX\vec{w} \\
&= |\vec{y}|^2 + \vec{w}^TX^TX\vec{w} - 2\vec{w}^TX^T\vec{y} 
\end{aligned}
$$

$$
\begin{aligned}
\nabla_{\vec{w}} \mathcal{L} &= \begin{pmatrix}\partial_{w_1} \mathcal{L} \\ \partial_{w_2} \mathcal{L}\end{pmatrix} \\
&= 0 - 2 X^T \vec{y} + 2 X^T X \vec{w} \\
&= 2X^T(X \vec{w} - \vec{y}) \\
\end{aligned}
$$

At the optimum value of $\vec{w}$:

$$
\begin{aligned}
\nabla_{\vec{w}} \mathcal{L} &= 0 \\
2X^T (X \vec{w} - \vec{y}) &= 0 \\
X^T X \vec{w} &= X^T \vec{y} \\
\vec{w} &= (X^T X)^{-1} X^T \vec{y}
\end{aligned}
$$

This is equivalent to the [[linear-algebra#Inverse|Moore-Penrose pseudoinverse]] of $X$ applied to $\vec{w}$


```python
import numpy as np
import matplotlib.pyplot as plt

n = 100
x = np.linspace(-10, 10, n)
y = (3 * x - 2) + 10 * np.random.randn(n)
X = np.stack((np.ones(n), x)).T 

w = np.linalg.inv(X.T @ X) @ X.T @ y

# Plot
plt.style.use('seaborn-v0_8-whitegrid')

plt.figure(figsize=(8, 5))

plt.scatter(x, y, alpha=0.6, label='Data points', color='#4c72b0')
plt.plot(x, X @ w, color='#c44e52', linewidth=2, label='Least Squares Fit')

plt.title('Linear Regression Fit', fontsize=14)
plt.xlabel('X', fontsize=12)
plt.ylabel('Y', fontsize=12)
plt.legend(frameon=True)
plt.tight_layout()

plt.show()
```

![[least-squares.png]]