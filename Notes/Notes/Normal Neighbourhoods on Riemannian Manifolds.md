---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[The Exponential Map on Riemannian Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]]

**Def:** Because $d(\exp)_0$ is invertible, the inverse function theorem guarantees that there exists a neighbourhood $V$ of the origin in $T_p M$ and a neighbourhood $U$ of $p$ in $M$ such that ${\exp_p: V\to M}$ is a diffeomorphism. A neighhourhood $U$ of $p\in M$ that is diffeomorphic image under $\exp_p$ of a *star-shaped* neighbourhood of $0\in T_p M$ is called a *normal neighbourhood of $p$.*

Every orthonormal basis $(b_i)$ for $T_p M$ determines a basis isomorphism $B: \Bbb R^n\to T_p M$ by $B(x^1,\dots, x^n )= x^ib_i$. If $U= \exp_p(V)$ is a normal neighbourhood of $p$, we can combine this isomorphism with the exponential map to get a smooth coordinate map $$\varphi:= B^{-1}\circ (\exp_p|_V)^{-1}: U\to\Bbb R^n, $$
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     T_pM\arrow[r, "B^{-1}"] & \Bbb R^n \\
     U \arrow[u, "(\exp_p|_V)^{-1}"]\arrow[ur, "\varphi"]
   \end{tikzcd}
\end{document}
```
Such coordinates are called *Riemannian or pseudo-Riemannian noormal coordinates centered at $p$.*

**Uniqueness of Normal Coordinates:** Let $(M, g)$ be a Riemannian or psuedo-Riemannian $n$-manifold, $p$ a point of $M$, and $U$ a normal neighbourhood of $p$. For every normal coordinate chart on $U$ centered at $p$, the coordinate basis is orthonormal at $p$; and for every orthonormal basis $(b_i)$ for $T_p M$, there is a uniqye normal coordinate chart $(x^i)$ on $U$ such that $\partial_i|_p = b_i$ for ${i= 1,\dots, n}$. In the Riemannian case, any two normal coordinate charts $(x^i)$ and $(\widetilde x^j)$ are related by $$\widetilde x^j = A^j_i x^i $$for some constant matrix $(A^j_i)\in \text O(n)$. 

**Properties of Normal Coordinates:** Let $(M, g)$ be a Riemannian or psuedo-Riemannian $n$-manifold, and let $(U, (x^i))$ be any normal coordinate chart centered at $p\in M$.
- Then coordinates of $p$ are $(0, \dots, 0)$.
- The components of the metric at $p$ are $g_{ij} = \delta_{ij}$ if $g$ is Riemannian, and $g_{ij} = \pm\delta_{ij}$ otherwise.
- For every $v = v^i\partial_i|_p \in T_p M$, the geodesic $\gamma_v$ starting at $p$ with initial velocity $v$ is represented in normal coordinates by the line$$\gamma_v(t) = (tv^1,\dots, tv^n), $$as long as $t$ is in some interval containing $0$ such that $\gamma_v[I]\subseteq U$.
- The Christoffel symbols in these coordinates vanish at $p$.
- All the first partial derivatives of $g_{ij}$ in these coordinates vanish at $p$. 

Because they are given by the simple formula above, the geodesics starting at $p$ and lying in a normal neighbourhood of $p$ are called *radial geodesics*. 

**Prop:** Suppose $(M, g)$ is a Riemannian manifold and $(U, \varphi)$ is a smooth coordinate chart on a neighbourhood of $p\in M$ such that $\varphi(p) = 0$ and $\varphi[U]$ is a [[Normed Vector Spaces#^525c9d|star-shaped]] with respect to $0$. Then this chart is a normal coordinate chart for $g$ iff $g_{ij}(p) = \delta_{ij}$ and the following identity is satisfied on $U$:$$x^i x^j \Gamma_{ij}^k (x) = 0. $$
# Geodesic Balls and Spheres

**Def:** If $\varepsilon >0$ is a number such that $\exp_p$ is a diffeomorphism from the ball $B_\varepsilon(0)\subseteq T_p M$ to its image, where the radius of the ball is measured with respect to the norm defined by $g_p$, then the image $\exp_p[B_\varepsilon(0)]$ is a normal neighbourhoof of $p$, called a *geodesic ball in $M$*, or sometimes an *open geodesic ball* for clarity.

Also, if the closed ball $\overline B_\varepsilon(0)$ is contained in an open set $V\subseteq T_p M$ on which $\exp_p$ is a diffeomorphism onto its image, then $\exp_p[\overline B_\varepsilon(0)]$ is called a *closed geodesic ball*, and $\exp[\partial B_\varepsilon(0)]$ is called a *geodesic sphere*.

**Obs:** We see that every closed geodesic ball is contained in an open geodesic ball of larger radius. In Riemannian normal coordinates centered at $p$, the open and closed geodesic balls and geodesic spheres centred at $p$ are just the coordinate balls and spheres.

**Def:** Suppose $U$ is a normal neighborhood of $p\in M$. Given any normal coordinates $(x^i)$ on $U$ centred at $p$, define the *radial distance function* $r: U\to \Bbb R$ by $$r(x) := \sqrt{\sum_{i = 1}^n (x^i)^2}, $$and the *radial vector field* on $U\setminus\set{p}$, denoted by $\partial_r$, by $$\partial_r := \frac{x^i}{r(x)}\frac{\partial}{\partial x^i}. $$
**Lemma:** In every normal neighbourhood $U$ of $p\in M$, the radial distance function and the radial vector field are well defined, indepently of the choice of normal coordinates. Both $r$ and $\partial_r$ are smooth on $U\setminus \{p\}$, and $r^2$ is smooth on all of $U$. 

**Th (The Gauss Lemma):** Let $(M, g)$ be a Riemannian manifold, let $U$ be a geodesic ball centred at $p\in M$, and let $\partial_r$ denote the radial vector fueld on $U\setminus\{p\}$. Then $\partial_r$ is a unit vector field orthogonal to the geodesic spheres in $U\setminus\{p\}$.

**Cor:** Let $U$ be a geodesic ball centred at $p\in M$, and let $r$ and $\partial_r$ be the radial distance and radial vector fields as defined above. Then $\text{grad }r = \partial_r$ on $U\setminus\{p\}$.

**Prop:** Let $(M, g)$ be a Riemannian manifold. Suppose $p\in M$ and $q$ is contained in a geodesic ball around $p$. Then, up to reparametrisation, the radial geodesic from $p$ to $q$ is the unique minimizing curve in $M$ from $p$ to $q$. 

**Cor:** Let $(M, g)$ be a connected Riemannian manifodl and $p\in M$. Within every open or closed geodesic ball around $p$, the radial distance function $r(x)$ is equal to the Riemannian distance from $p$ to $x$ in $M$.

**Cor:** In a connected Riemannian manifold, every open or closed geodesic ball is also an open or closed [[Topology of Metric Spaces|metric ball]] of the same radius, and every geodesic sphere is a metric sphere of the same radius. 

**Notation:** We can use the new notation.
- $B_c(p) = B_M(p, c) := \exp_p[B_c(0)]$, 
- $\overline B_c(p) = \overline B_M(p, c) := \exp_p[\overline B_c(0)]$, and 
- $S_c(p) = S_M(p, c) := \exp_p[\partial B_c(0)]$.
This is because of the correspondence betweeen the metric balls, and geodesic balls. 

## Uniformly Normal Neighbourhoods

**Def:** Let $(M, g)$ be a Riemannian manifold. A subset $W\subseteq M$ is called *uniformly normal* if there exists some $\delta>0$ such that $W$ is contained in a geodesic ball of radius $\delta$ around each of its points. If $\delta$ is any such constant, we will also say that $W$ is *uniformly $\delta$-normal*. 

**Obs:** We see that every subset of a uniformly $\delta$-normal set is itseld uniformly $\delta$-normal. 

**Uniformly Normal Neighbourhood Lemma:** Given $p\in M$ and any neighbourhood $U$ of $p$, there exists a uniformly normal neighboudhood of $p$ contained in $U$.

**Th:** Every Riemannian geodesic is locally minimizing.

**Def:** Given a Riemannian manifold without boundary, for each point $p\in M$ we define the *injectivity radius of $M$ at $p$,* denoted $\text{inj}(p)$, to be the supremum of all $a>0$ such that $\exp_p$ is a diffeomorphism from $B_a(0) \subseteq T_p M$ onto its image. If there is no upper bound to the radii of such balls, thne we set $\text{inj}(p) = \infty$. Then we define the *injectivity radius of $M$*, denoted by $\text{inj}(M)$, to be the infimum of $\text{inj}(p)$ as $p$ ranges over points of $M$. It can be zero, positive, or infinite. ^dc2f8d

**Lemma:** If $(M, g)$ is a compact Riemannian manifold without boundary, then $\text{inj}(M)$ is positive.

**Prop:** If $(M, g)$ is a connected Riemannian manifold and $M$ has a positive or infinite injectity radius, then it is [[Complete Riemannian Manifolds|complete]]. 

**Def:** Let $(M, g)$ be a Riemannian manifold. A subset $U\subseteq M$ is siad to be *geodesically convex* if for each $p, q\in U$, there is a unique minimizing geodesic segment from $p$ to $q$ in $M$, and the image of the geodesic lies entirely on $U$.

**Th:** Let $(M, g)$ be a Riemannian manifold. For each $p\in M$, there exists $\varepsilon_0>0$ such that every geodesic ball centered at $p$ of radius less than or equal to $\varepsilon_0$ is geodesically convex.

**Def:** Suppose $(M, g)$ is a Riemannian manifold. For each $x\in M$, define the *convexity radius of $M$ at $x$*, denoted by $\text{conv}(x)$, to be the supremum of all $\varepsilon>0$ such that there is a geodeiscally convex ball if radius $\varepsilon$ centered at $x$.

**Prop:** Suppose $(M, g)$ is a Riemannian manifold. We see that $\text{conv}(x)$ is a continuous funciton of $x$.