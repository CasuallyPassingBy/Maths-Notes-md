---
tags:
  - GroupTheory
  - DifferentialGeometry
---
Subjects: [[Group Theory]], [[Differential Geometry]]
Links: [[Solvable Groups]], [[Lie Groups]], [[Lie Algebra of a Lie Group]], [[Lie Algebras]], [[Simple, Solvable, and Nilpotent Lie Algebras]]

**Def:** Let $\text{Sol}$ denote the following $3$-dimensional Lie group of $\text{GL}(3, \Bbb R)$:  $$\text{Sol}:= \left\{\left. \begin{pmatrix} e^z & 0 & x \\ 0 & e^{-z} & y \\0&0&1\end{pmatrix}\; \right\rvert\; x, y, z\in \Bbb R\right\}.$$
Let us note that it is a subgroup of the faithful representation of the Euclidean group, $\text E(2)$, restricted to matrices of the form $\exp\left(z\begin{pmatrix}1 & 0 \\ 0 &-1\end{pmatrix}\right)$, then we see that $\text{Sol}$ is isomorphic to the semidirect product of $\Bbb R^2$ and $\Bbb R$, where $\phi: \Bbb R \to \text{Aut}(\Bbb R^2)$ is defined by $$\phi(z)(x, y) = (xe^z, ye^{-z}).$$In particular, $\text{Sol} \cong \Bbb R^2\rtimes_\phi \Bbb R$. 

We see that $$\begin{pmatrix} e^z & 0 & x \\ 0 & e^{-z} & y \\0&0&1\end{pmatrix}\begin{pmatrix} e^c & 0 & a \\ 0 & e^{-c} & b \\0&0&1\end{pmatrix}= \begin{pmatrix} e^{z+c} & 0 & x+ae^{z} \\ 0 & e^{-(z+c)} & y+be^{-z} \\0&0&1\end{pmatrix},$$and$$\begin{pmatrix} e^z & 0 & x \\ 0 & e^{-z} & y \\0&0&1\end{pmatrix}^{-1} = \begin{pmatrix} e^{-z} & 0 & -xe^{-z} \\ 0 & e^{z} & -ye^{z} \\0&0&1\end{pmatrix} $$

**Cor:** $\text{Sol}$ is contractible and, in particular, is simply connected.

**Prop:** The Lie algebra of $\text{Sol}$ is isomorphic to the Lie algebra $\frak sol$ consisting of the matrices of the form $$\mathfrak{sol} := \left\{\left. \begin{pmatrix} z & 0 & x \\ 0 & {-z} & y \\0&0&0\end{pmatrix}\; \right\rvert\; x, y, z\in \Bbb R\right\}.$$We see that the natural basis for $\frak sol$ is given by $$
X := \begin{pmatrix}0&0&1\\0&0&0\\0&0&0\end{pmatrix}, \quad 
Y := \begin{pmatrix}0&0&0\\0&0&1\\0&0&0\end{pmatrix},\quad 
Z := \begin{pmatrix}1&0&0\\0&-1&0\\0&0&0\end{pmatrix}.$$Additionally, we see that $$[Z, X] = X, \quad [Z, Y] = -Y, \quad [X, Y] = 0. $$

**Prop:** Let $g = \begin{pmatrix} e^z & 0 & x \\ 0 & e^{-z} & y \\0&0&1\end{pmatrix}$, and $X = \begin{pmatrix} x_3 & 0 & x_1 \\ 0 & -x_3 & x_2 \\0&0&0\end{pmatrix}$, then  $$\text{Ad}_g (X) = \begin{pmatrix} x_3 & 0 & -xx_3+x_1e^z \\ 0 & -x_3 & -yx_3 +x_2e^{-z} \\0&0&0\end{pmatrix}.$$We see that $\text{Ad}[\text{Sol}]$ is unbounded. 

**Cor:** $\text{Sol}$ doesn't admit a [[Invariant Riemannian Metrics on Lie Groups|bi-invariant metric]], even if it admits several left-invariant metrics.

We can use the [[Lie Algebra of a Lie Group#Left Invariant $k$-forms|Maurer-Cartan form]], and see that it is $$\omega=g^{-1}dg = \begin{pmatrix} dz & 0 & e^{-z}dx \\ 0& -dz& e^{z}dy\\ 0&0&0\end{pmatrix}.$$With these we can get a left invariant metric  $$ds^2 = e^{-2z}dx^2+ e^{2z}dy^2+ dz^2.$$
**Prop:** $\frak sol$ is a [[Simple, Solvable, and Nilpotent Lie Algebras|solvable Lie algebra]], but not a [[Simple, Solvable, and Nilpotent Lie Algebras|nilpotent Lie algebra]]. 

**Cor:** $\text{Sol}$ is a [[Solvable Groups|solvable]] Lie group, but not a [[Nilpotent Groups|nilpotent]] Lie group. 