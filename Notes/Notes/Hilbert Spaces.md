---
tags:
  - FunctionalAnalysis
---
Links: [[Vector Spaces]], [[Inner Products and Norms]], [[Complete Metric Spaces]], [[Lp spaces]], [[ellp spaces]], [[Bounded Linear Operators]]

**Def:** Let $(V, \langle \cdot, \cdot \rangle)$ be an inner product space, we say that the inner product is strictly positive definite if $\|v\| = 0$ iff $v = 0$.

**Def:** An inner product space where the inner product is strictly positive-definite, and is complete with the induced norm is a *Hilbert space*. If either of the conditions fail, the space is a called a *pre-Hilbert space*

We see that $\Bbb R^n$ and $\Bbb C^n$ are examples of finite dimensional Hilbert spaces.  While $\ell^2(\Bbb Z)$ and $\ell^2(\Bbb N)$ are examples of infinite dimensional Hilbert spaces. An extremely important example are the $L^2[a,b]$ spaces.

**Cauchy-Schwarz Inequality:** Let $H$ be a real/complex space equipped with an inner product. The inner product and norm satisfy  $$|\langle x, y\rangle | \le \|x\|\|y\|$$for all $x, y\in H$.

**Prop:** If $H$ is a Hilbert space and if $C$ is a nonempty closed convex subset of $C$, then there is a unique point $y\in C$ that satisfies $$\|y\| = \inf\{\|z\|\mid z\in C\}. $$
**Prop:** Let $H$ be a Hilbert space, and let $H_0$ be a closed linear subspace of $H$.If $x\in H$, then there is a unique point $y\in H_0$ such that $$\|x-y\| = \inf\{\|x-z\| \mid z\in H\},$$and for each $z\in H_0$, we know that $\langle x-y, z\rangle = 0$. 

**Def:** Let $f:V \to W$ be a function between two complex vector spaces is said to be *anti-linear* or *conjugate linear* if
- $f(x+y) = f(x) + f(y)$
- $f(\lambda x) = \overline\lambda f(x)$
holds for every $x, y\in V$ and every complex number $\lambda$, where $\overline \lambda$ denotes the complex conjugate of $\lambda$.

**Th (Riesz):** Let $H$ be a Hilbert space and let $\varphi: H \to\Bbb F$ be a bounded linear functional. Then there exists a unique element $y\in H$ such that  $$\varphi(x) = \langle x, y\rangle $$for all $x\in H$. This element $y\in H$ satisfies $$\|y\| = \sup_{x\in H\setminus\{0\}} \frac{|\langle x, y\rangle|}{\|x\|} = \|\varphi\|.  $$Thus the map $H\to H^*:y\mapsto\langle \cdot,y \rangle$ is an anti-linear isometry of normed vector spaces.  ^5caf0d

**Prop:** Let $V$ be an inner product space, and for each $y\in V$ define $F_y:= V \to \Bbb R$ and $F_y(x) := \langle x, y\rangle$. We know that $F_y\in V^*$, $\|F_y\| = \|y\|$, and if $y\neq y'$, then $F_y \neq F_{y'}$. In addition, if $V$ is a Hilbert space and $F\in V^*$, then there is a unique element $y\in V$ such that $F = F_y

**Def:** Let $H$ be a Hilbert space. If $S$ is a subset of $H$, we define the *orthogonal complement* of $S$ by $$S^\bot := \{y\in H \mid \langle x, y\rangle = 0 \text{for all } x\in S\}. $$
**Cor:** Let $H$ be a Hilbert space and let $E$ be a closed subspace of $H$. Then $H = E \oplus E^\bot$.

**Def:** Let $H$ be an infinite-dimensional real Hilbert space. A sequence $(e_n)_{n<\omega}$  is $H$ is called a *countable orthonormal basis* if $$\begin{align*}
\langle e_i, e_j \rangle &= \delta_{ij} \qquad \text{for all }i, j <\omega, \\
\langle x, e_i\rangle &= 0 \quad \text{for all }i <\omega \implies x = 0.
\end{align*}
$$
If $(e_n)$ is an orthonormal basis, then $\{e_i\mid i <\omega\}$ is linearly independent, and the set $E := \text{span}(\{e_i \mid i <\omega\})$ is a dense linear subspace of $H$.

**Prop:** An infinite dimensional Hilbert space $H$ admits a countable orthogonal  basis iff it is separable. 

**Prop:** Let $H$ be a separable Hilbert space and let $(e_n)_{n<\omega}$ be an orthonormal basis. The map $\ell^2\to H: x = (x_n)_{n<\omega} \mapsto \sum_{n<\omega} x_n e_n$ is well-defined and defines a Hilbert space isometry. Deduce that $$x = \sum_{n<\omega} \langle x, e_n\rangle e_n, \qquad \|x\|^2 = \sum_{n<\omega} \langle x, e_n\rangle^2\qquad \text{for all }x\in H. $$