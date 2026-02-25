---
title: Linear Algebra
tags: 
    - MAN
    - linear-algebra
date: "2026-02-20"
---

## Dot product 

Let $\vec{a}, \vec{b} \in \mathbb{R}^n$ be vectors.

The dot product is defined as $\vec{a} \cdot \vec{b} = \vec{a}^T \vec{b} = \sum_{i=0}^n a_i b_i$

**Properties**
- $\vec{a} \cdot \vec{a} = \sum a_i^2 = |\vec{a}|$
- $\vec{a}\vec{b} = |\vec{a}||\vec{b}|\cos\theta$, where $\theta$ is the angle between the two vectors.

## Matrix multiplication

Let $A \in \mathbb{R}^{m \times n}$ and $B \in \mathbb{R}^{n \times p}$ be matrices.

$A_{ij}$ denotes the entry of $A$ in row $i$ and column $j$.

Define the product of $A$ and $B$ as
$(AB)_{ij} = \sum_{k=1}^n A_{ik}B_{kj}$

Matrix multiplication is:

- Left-distributive: $A(B + C) = AB + AC$
- Right-distributive: $(A + B)C = AC + BC$[^1]
- Associative: $(AB)C = A(BC)$
- NOT necessarily commutative: $AB \neq BA$[^2]

[^1]: Since matrix multiplication is not commutative, left- and right- distributivity are not equivalent.
[^2]: Some matrices, such as diagonal matrices, do commute.

An identity matrix, $I_n \in \mathbb{R}^{n\times n}$ is a diagonal matrix such that $I_{n\times n} A = A$.

$ I_{ij} = \delta_{ij} = \begin{cases}1 & i=j \\ 0 & i \neq j\end{cases} $, where $\delta$ is the Kronecker delta.

$$
\begin{aligned}
(IA)_{ij} &= \sum_{k=1}^n I_{ik}A_{kj} \\
          &= \sum_{k=1}^n \delta_{ik}A_{kj} \\
          &= \delta_{ii}A_{ij} \\
          &= A_{ij} \\
\end{aligned}
$$


## Einstein summation notation

Matrix products, etc. can be written in a shorthand notation, where the summation symbol is dropped.

Any indices ($i$, $j$, $k$) are implicitly taken to be summed over.

$$
\begin{aligned}
(AB)_{ij} &= \sum_{k=1}^n A_{ik}B_{kj} \\
          &= A_{ik}B_{kj}
\end{aligned}
$$

$$
\begin{aligned}
(A\vec{v})_{i} &= \sum_{j=1}^n A_{ij}\vec{v}_{j} \\
&= A_{ij}\vec{v}_j
\end{aligned}
$$

etc.

## Transpose

The transpose of an $m \times n$ matrix $A$ is called $A^T$ and involves flipping every element along the diagonal.

- $A^{T}_{ij} = A_{ji}$
- $A \in \mathbb{R}^{m \times n} \iff A^T \in \mathbb{R}^{n \times m}$
- $(A + B)^T = A^T + B^T$
- $(AB)^T = B^T A^T$

$$
\begin{aligned}
(AB)^T_{ij} &= (AB)_{ji} \\
&= A_{jk}B_{ki} \\
&= A^T_{kj}B^T_{ik} \\
&= B^T_{ik} A^T_{kj} \\
&= (B^T A^T)_{ij} \\
\therefore (AB)^T &= B^T A^T
\end{aligned}
$$

## Inverse

For some (but not all) $n \times n$ matrices, $M$, there exists a matrix, $M^{-1}$ such that $MM^{-1} = M^{-1}M = I_{n \times n}$

- $I^{-1} = I$
- $(AB)^{-1} = B^{-1}A^{-1}$

**Proof:**
$$
\begin{aligned}
(B^{-1}A^{-1})(AB) &= B^{-1} (A^{-1} A) B \\
&= B^{-1} I B \\
&= B^{-1} B \\
&= I \\
\therefore (AB)^{-1} &= B^{-1} A^{-1}
\end{aligned}
$$

Unlike the transpose, $(A+B)^{-1} \neq A^{-1} + B^{-1}$

If $||M|| = 0$, $M$ does not have an inverse.

The inverse of non-invertible matrices (including non-square matrices) can be approximated by the Moore-Penrose pseudoinverse:

$$
A^+ = (A^T A)^{-1} A^T
$$

## Eigenvalues and eigenvectors

$\vec{v}$ is an **eigenvector** of an $n \times n$ matrix, $M$ iff 
$M\vec{v} = \lambda \vec{v}$ where $\vec{v}$ is a non-zero vector.

$\lambda_i$ is the eigenvalue associated with eigenvector $\vec{v}_i$

$$
\begin{aligned}
M\vec{v} = \lambda\vec{v} &\iff (M - \lambda I)\vec{v} = 0 \\
\vec{v} \neq \vec{0} &\implies ||M - \lambda I|| = 0
\end{aligned}
$$

$||M - \lambda I|| = 0$ is a degree $n$ polynomial, so there are at most $n$ pairs of eigenvalues and eigenvectors.

## Diagonalisation

Diagonalisation of a matrix $M$ involves finding a basis in which $M$ is a diagonal matrix, allowing us to exploit the useful properties of diagonal matrices (such as commutativity).

A matrix, $M \in \mathbb{R}^{n \times n}$ is diagonalisable iff $M$ has $n$ linearly independent eigenvectors, $\vec{v}_1, \dots, \vec{v}_n$ and corresponding eigenvalues $\lambda_1, \dots, \lambda_n$.

These eigenvectors form a basis which spans $\mathbb{R}^n$. Thus, a vector $\vec{x} \in \mathbb{R}^n$ can be written as a linear combination of eigenvectors: $\vec{x} = \sum_i \alpha_i \vec{v}_i$ where $\alpha_i = \vec{x} \cdot \vec{v}_i$

$$
\begin{aligned}
M \vec{x} &= M \left(\sum_i \alpha_i \vec{v}_i\right) \\
&= \sum_i \alpha_i M \vec{v}_i \\
&= \sum_i \alpha_i \lambda_i \vec{v}_i
\end{aligned}
$$

After this change of basis, the action of $M$ on $\vec{x}$ is to scale each component by its corresponding eigenvalue. This is equivalent to $M$ being a diagonal matrix in this basis. 

$M = Q \Lambda Q^{-1}$ 
where 

$\Lambda_{ij} = \begin{cases}\lambda_i & i=j \\ 0 & i \neq j \end{cases}~$  and $~Q_{ij} = (\vec{v}_i)_j$ 

From this, it is clear that $M^k = Q \Lambda^k Q^{-1}$.

**Proof**

$$
\begin{aligned}
Q &= \begin{pmatrix}\vec{v}_1 \dots \vec{v}_n\end{pmatrix} \\
MQ &= \begin{pmatrix}M\vec{v}_1 \dots M\vec{v}_n\end{pmatrix} \\
&= \begin{pmatrix}\lambda_1\vec{v}_1 \dots \lambda_n\vec{v}_n\end{pmatrix} \\
&= Q \Lambda
\end{aligned}
$$

$$
\begin{aligned}
MQ &= Q\Lambda \\
MQQ^{-1} &= Q\Lambda Q^{-1} \\
M &= Q \Lambda Q^{-1}
\end{aligned}
$$
