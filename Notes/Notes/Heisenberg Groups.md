---
tags:
  - GroupTheory
  - DifferentialGeometry
---
Subjects: [[Group Theory]], [[Differential Geometry]]
Links: [[Lie Groups]], [[Invariant Riemannian Metrics on Lie Groups]], [[Upper Triangular Matrices]], [[Rings and Fields]], [[Semidirect Product of Groups]], [[Lie Algebra of a Lie Group]], [[Lie Algebras]]

**Def:** The *Heisenberg group* $H$ is the group of $3\times 3$ upper triangular matrices of the form $$\begin{pmatrix}1&a&c\\0&1&b\\0&0&1\end{pmatrix}$$under the operation of matrix multiplication. Elements $a,b$ and $c$ can be taken from any unital commutative ring. 

We see that, the Heisenberg group is really just a subgroup of the affine group $\text{Aff}(R^2)$, where $R$ is our unital commutative ring, the action of the element $\begin{pmatrix}1&a&c\\0&1&b\\0&0&1\end{pmatrix}$ on the vector $(x,  1)$ is corresponds to the affine transformation$$\begin{pmatrix}1&a\\0&1\end{pmatrix} x + \begin{pmatrix}c\\ b\end{pmatrix}.$$

This explains, their multiplication  $$\begin{pmatrix}1&a&c\\0&1&b\\0&0&1\end{pmatrix}\begin{pmatrix}1&a'&c'\\0&1&b'\\0&0&1\end{pmatrix}= \begin{pmatrix}1&a+a'&c+ab'+c'\\0&1&b+b'\\0&0&1\end{pmatrix},$$and inversion $$\begin{pmatrix}1&a&c\\0&1&b\\0&0&1\end{pmatrix}^{-1} = \begin{pmatrix}1&-a&ab-c\\0&1&-b\\0&0&1\end{pmatrix}.$$
**Def:** We can define the Heisenberg for higher dimensions Let $H_{2n+1}(R)$, or simply $H_{2n+1}$ when the ring is known, be the group of matrices of the form $$\begin{pmatrix}1&a^\top&c\\0&I_n&b\\0&0&1\end{pmatrix},$$where $a$ and $b$ are elements of $R^n$, and $I_n$ is the identity matrix of size $n$. We see that$$\begin{pmatrix}1&a^\top&c\\0&I_n&b\\0&0&1\end{pmatrix}\begin{pmatrix}1&(a')^\top&c'\\0&I_n&b'\\0&0&1\end{pmatrix} = \begin{pmatrix}1&(a+a')^\top&c+c'+a^\top b'\\0&I_n&b+b'\\0&0&1\end{pmatrix},$$and  $$\begin{pmatrix}1&a^\top&c\\0&I_n&b\\0&0&1\end{pmatrix}^{-1} = \begin{pmatrix}1&-a^\top&-c+a^\top b\\0&I_n&-b\\0&0&1\end{pmatrix}.$$Importantly, we see that the commutator of two objects is a $$\left[\begin{pmatrix}1&a^\top&c\\0&I_n&b\\0&0&1\end{pmatrix},\begin{pmatrix}1&(a')^\top&c'\\0&I_n&b'\\0&0&1\end{pmatrix}\right] = \begin{pmatrix}1&0&a^\top b-a'^\top b \\0&I_n&0\\0&0&1\end{pmatrix}$$

We see that $[H_{2n+1}, H_{2n+1}] = Z(H_{2n+1})$, that means that $H_{2n+1}$ is [[Nilpotent Groups|nilpotent]]. 

**Prop:** Let $R$ be a unital commutative ring. Then, $H_{2n+1}(R)$ is isomorphic to the semidirect product of $R^n \times R$ and $R^n$, with $\varphi:R^n\to \text{Aut}(R^n\times R)$ defined by $$\varphi(a)(b, c) = (b, c+a^\top b), $$and $$H_{2n+1}(R) \cong (R^n \times R) \rtimes_\varphi R^n.$$
# Real Heisenberg Group

We see that $H_{2n+1}(\Bbb R)$, $H_{2n+1}$ from now on, is a $(2n+1)$-dimensional Lie group. 

**Cor:** We see that $H_{2n+1}$ is contractible, in particular is [[Fundamental Group of a Topological Space|simply-connected]].

**Prop:** The Lie algebra of $H_{2n+1}$, denoted here by $\mathfrak h_{2n+1}$,  consists of matrices of $$\begin{pmatrix}0&a^\top&c\\0&0_n&b\\0&0&0\end{pmatrix},$$where $a$ and $b$ are elements of $\Bbb R^n$, and $0_n$ is the zero matrix of size $n$. By letting $e_1,\dots, e_n$ be the canonical basis of $\Bbb R^n$ and setting $$p_i := \begin{pmatrix}0&e_i^\top&0\\0&0_n&0\\0&0&0\end{pmatrix}, \quad q_j := \begin{pmatrix}0&0&0\\0&0_n&e_j\\0&0&0\end{pmatrix}, \quad z:= \begin{pmatrix}0&0&1\\0&0_n&0\\0&0&0\end{pmatrix},$$the associated Lie algebra can be characterised by $$[p_i, q_j] = \delta_{ij}z, \quad [p_i, z] = 0, \quad  [q_i, z] = 0, $$where $p_1,\dots, p_n, q_1,\dots, q_n, z$ are the algebra generators. In particular, $z$ is a central element of the Heisenberg Lie algebra. 

**Prop:** We see that $\mathfrak h_{2n+1}$ is a [[Simple, Solvable, and Nilpotent Lie Algebras|solvable Lie algebra]]. 

**Lemma:** If $u\in \mathfrak h_{2n+1}$, then $u^3 = 0$. 

**Prop:** If $u\in \mathfrak h_{2n+1}$, then$$\exp(u) = I_{n+2} + u + \frac12 u^2 = \begin{pmatrix}1&a^\top&c+ \frac12 a^\top b\\0&I_n&b\\0&0&1\end{pmatrix}. $$We see that the exponential map is a diffeomorphism from $\mathfrak h_{2n+1}$ to $H_{2n+1}$. 

**Prop:** Let $g = \begin{pmatrix}1&a^\top&c\\0&I_n&b\\0&0&1\end{pmatrix}$, and $X = \begin{pmatrix}0&x_1^\top&x_3\\0&0_n&x_2\\0&0&0\end{pmatrix},$ then $$\text{Ad}_g(X) = \begin{pmatrix}0&x_1^\top&x_3 + a^\top x_2-b^\top x_1 \\0&0_n&x_2\\0&0&0\end{pmatrix}.$$It is clear to see that $\text{Ad}[H_{2n+1}]$ is unbounded.

**Cor:** $H_{2n+1}$ doesn't admit a [[Invariant Riemannian Metrics on Lie Groups|bi-invariant metric]], even if it admits several left-invariant metrics. 

We can calculate a left-invariant metric via the [[Lie Algebra of a Lie Group#Left Invariant $k$-forms|Maurer-Cartan form]]. The Maurer-Cartan form is $$\omega = g^{-1}dg = \begin{pmatrix}0&(dx)^\top&dz- x^\top dy \\0&0_n&dy\\0&0&0\end{pmatrix}, $$where $$g= \begin{pmatrix}1&x^\top&z\\0&I_n&y\\0&0&1\end{pmatrix}.$$If we consider the generators to be orthonormal, then the left-invariant metric is $$ds^2 = (dx)^\top dx + (dy)^\top dy + (dz- x^\top dy)^2.  $$