---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Local Distance Functions on Riemannian Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]], [[Tubular Neighbourhoods on Riemannian Manifolds#Fermi Coordinates|Fermi Coordinates on Riemannian Manifolds]]

**Def:** Let $(M, g)$ be an $n$-dimensional Riemannian manifold. Smooth local coordinates on an open subset $U\subseteq M$ are called *semigeodesic coordinates* if each $x^n$-coordinate curve ${t\mapsto (x^1, \dots, x^{n-1}, t)}$ is a unit-speed geodesic that meets each level set of $x^n$ orthogonanlly. 

**Prop (Characterization of Semigeodesic Coordinates):** Let $(M, g)$ be a Riemannian $n$-manifold, and let $(x^1, \dots, x^n)$ be smooth coordinates on an open subset of $M$. The following are equivalent.
- $(x^i)$ are geodesic coordinates.
- $\|\partial_n \|_g = 1$ and $\langle \partial_\alpha, \partial_n\rangle_g = 0$ for $\alpha = 0, \dots, n-1$.
- $\|dx^n\|_g = 1$ and $\langle dx^\alpha, dx^n\rangle_g = 0$ for $\alpha = 0, \dots, n-1$.
- $\|\text{grad }x^n\|_g = 1$ and $\langle \text{grad }x^\alpha, \text{grad }x^n\rangle_g = 0$ for $\alpha = 0, \dots, n-1$.
- $x^n$ is a local distance function and $x^1, \dots, x^{n-1}$ are constant along the integral curves of $\text{grad }x^n$.
- $\text{grad }x^n = \partial_n$.

**Cor:** Let $(x^i)$ be semigeodesic coordinates on an open subset of a Riemannian $n$-manifold $(M,g )$.
- The metric has the following coordinate expression: $$g = (dx^n)^2 + g_{\alpha\beta}(x^1,\dots, x^{n-1}) dx^\alpha dx^\beta. $$
- The Christoffel symbols of $g$ have the following coordinate expressions: $$\begin{align*}
  \Gamma^n_{nn} &= \Gamma^\alpha_{nn} = \Gamma ^n_{\alpha n} = \Gamma^n_{n \alpha} = 0, \\
  \Gamma^n_{\alpha\beta} &= -\frac 12\partial_n g_{\alpha\beta}, \\
  \Gamma^\beta_{n \alpha} &= \Gamma^\beta_{\alpha n} = \frac 12\gamma^{\beta\gamma}\partial_n g_{\alpha\gamma}, \\
  \Gamma^\gamma_{\alpha\beta} &= \widehat \Gamma^\gamma_{\alpha\beta},
  \end{align*} $$where for each fixed value of $x^n$ , the quantities $\widehat\Gamma^\gamma_{\alpha\beta}$ are the Christoffel symbols in $(x^\alpha)$ coordinates for the induced metric $\hat g$ on the level set $x^n = \text{constant}$. 

**Example (Fermi Coordinates for a Hypersurface):** Suppose $P$ is an embedded hypersurface in a Riemannian manifold $(M,g )$, and let $(x^1, \dots, x^{n-1}, v)$ be any Fermi coordinates for $P$ on an open subset $U\subseteq M$. In this case, the function $r$ is just $r(x, v) = |v|$, so $v$ is a local distance function from $U\setminus P$. We see that there is a neighbouhood $U_0$ of $P$ on which $|v|$ is equal to the distance from $P$. Moreover, reduces to $\partial_r = \pm \partial/\partial_v$, which is equal to $\text{grad }|v|$, so the Fermi coordinates for a hypersurface are autmaitcally semigeodesic coordinates.

**Example (Boundary Normal Coordinates):** 