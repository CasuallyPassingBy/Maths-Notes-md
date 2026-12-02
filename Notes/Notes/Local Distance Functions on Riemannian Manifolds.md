---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[The Riemannian Distance Function]], [[Embedded Smooth Submanifolds]], [[Normal Neighbourhoods on Riemannian Manifolds]], [[Tubular Neighbourhoods on Riemannian Manifolds]], [[The Exponential Map on Riemannian Manifolds]]

**Def:** Suppose $(M, g)$ is a connected Riemannian manifold and $S\subseteq M$ is any subset. For each point $x\in M$, we define the *distance from $x$ to $S$* to be $$d_g(x, S) := \inf_{p\in S} d_g(x, p). $$
**Lemma:** Suppose $(M, g)$ is a connected Riemannian manifold and $S\subseteq M$ is any subset.
- $d_g(x, S) \le d_g(x, y) + d(y, S)$ for all $x, y\in M$.
- $x\mapsto d_g(x, S)$ is a continuous function on $M$.

**Th:** Suppose $(M, g)$ is a connected Riemannian manifold, $S\subseteq M$ is arbitrary, and ${f: M \to [0,\infty)}$ is the distance to $S$, that is, $f(x) := d_g(x, S)$ for all $x\in M$. If $f$ is continuously differentiable on some open subset $U\subseteq M\setminus S$, then $\|\text{grad }f\|_g = 1$ on $U$.

**Def:** If $(M, g)$ is a Riemannian manifold and $U\subseteq M$ is an open subset, we define a *local distance function on $U$* to be continuously differentiable $f: U \to \Bbb R$ such that $\|\text{grad }f\|_g = 1$ in $U$.

**Th:** Suppose $(M,g)$ is a Riemannian manifold and $f$ is a smooth local distance on an open subset $U\subseteq M$. Then $\nabla_{\text{grad } f} (\text{grad } f) = 0$, and each integral curve of $\text{grad } f$ is a unit-speed geodesic.

**Lemma:** Suppose $(M, g)$ is a Riemannian manifold, $K \subseteq M$, and $f: K \to \Bbb R$ is a continuous function whose restriction to some open set $W\subseteq K$ is a smooth local distance function. For every admissible curve $\sigma:[a_0, b_0] \to K$ such that $\sigma[(a_0, b_0)] \subseteq W$, we have $$L_g(\sigma) \ge |f(\sigma(b_0)) - f(\sigma(a_0))|.$$
**Th:** Suppose $(M, g)$ is a Riemannian manifold, $U\subseteq M$ is an open subset, $S\subseteq U$, and ${f: U \to [0, \infty)}$ is a continuous function such that $f^{-1}\{0\} = S$ and $f$ is a smooth local distance function on $U\setminus S$. Then there is a neighbourhood $U_0\subseteq U$ of $S$ in which $f(x)$ is equal to the distance in $M$ from $x$ to $S$.

**Cor:** Let $(M, g)$ be a Riemannian manifold, and let $f$ be a smooth local distance function on an open subset $U\subseteq M$. If $c$ is a real number such that $S = f^{-1}\{c\}$ is nonempty, then there is a neighbourhood $U_0$ of $S$ in $U$ on which $|f(x) -c|$ is equal to the distance in $M$ from $x$ to $S$. 

**Prop:** Suppose $(M, g)$ is a complete, connected Riemannian manifold, $S\subseteq M$ is closed subset, and $f:M \to \Bbb R$ is a continuous function such that $f^{-1}\{0\} = S$ and $f$ is smooth with unit gradient on $M \setminus S$. Then $f(x) = d_g(x, S)$ for all $x\in M$. 

## Distance Functions for Embedded Submanifolds

Suppose $(M, g)$ is a Riemannian $n$-manifold, without boundary, and $P\subseteq M$ is an embedded $k$-dimensional submanifold. Let $NP$ denote the normal bundle of $P$ in $M$, and let $U\subseteq M$ be a normal neighbourhood of $P$ in $M$, which is the diffeomorphic image of a certain open subset ${V\subseteq NP}$ under the normal exponential map.

**Prop:** Let $P$ be an embedded submanifold of a Riemannian manifold $(M, g)$ and let $U$ be any normal neighbourhood of $P$ in $M$. There exista a unique continuous function $r:U \to [0, \infty)$ and smooth vector field $\partial_r$ on $U\setminus P$ that have the following coordinate representation in terms of any Fermi coordinates $(x^1, \dots, x^k, v^1, \dots, v^{n-k})$ for $P$ on a subset $U_0\subseteq U$: $$
\begin{align*}
r(x^1, \dots, x^k, v^1, \dots, v^{n-k}) &:= \sqrt{\sum_{i = 1}^{n-k} (v^i)^2} \\
\partial_r &:= \frac{v^i}{r(x, v)}\frac{\partial}{\partial v^i}.
\end{align*}
$$
The functioon $r$ is smooth on $U\setminus P$, and $r^2$ is smooth on all of $U$.

**Def:** By analogy with the special case in which $P$ is a point, we call $r$ the *radial distance function for $P$* and $\partial_r$ the *radial vector field for $P$*.

**Th (Gauss Lemma for Submanifolds):** Let $P$ be an embedded submanifold of a Riemannian manifold $(M,g )$, let $U$ be a normal neighbourhood of $P$ in $M$, and let $r$ and $\partial_r$ be defined as above. On $U\setminus P$, $\partial_r$ is a unit vector field orthogonal to the level sets of $r$.

**Cor:** Let $P$ be an embedded submanifold of a Riemannian manifold $(M,g )$, let $U$ be a normal neighbourhood of $P$ in $M$, and let $r$ and $\partial_r$ be defined as above. 
- $\partial_r$ is equal to the gradient of $r$ on $U\setminus P$.
- $r$ is a local distance function.
- Each unit-speed geodesic $\gamma: [a, b)\to U$ with $\gamma'(a)$ normal to $P$ coincides with an integral curve of $\partial_r$ on $(a, b)$.
- $P$ has a tubular neighbourhood in which the distance in $M$ to $P$ is equal to $r$.

**Th:** Suppose $(M,g)$ is a connected Riemannian manifold, $P\subseteq M$ is a compact submanifold, and $U_\varepsilon$ is an $\varepsilon$-tubular neighbourhood of $P$. Then $U_\varepsilon$ is also an $\varepsilon$-neighbourhood in the metric space sense, and inside $U_\varepsilon$ the distance in $M$ to $P$ is equal to the function $r$ defined above.