---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Geodesics and Parallel Transport on Smooth Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[Complete Metric Spaces]], [[Smooth Riemannian Submersions]], [[Local Distance Functions on Riemannian Manifolds]], [[The Riemannian Distance Function]]

**Def:** A Riemannian or psuedo-Riemannian manifold $(M, g)$ is siad to be *geodesically complete* if every maximal geodesic is defined for all $t\in \Bbb R$, or equivalently if the domain of the [[The Exponential Map on Riemannian Manifolds|exponential map]] is all of $TM$. 

**Def:** Suppose $(M,g )$ is a connected Riemannian manifold,. If $\gamma: [a, b]\to M$ is a geodesic segment starting at $p$, let us say tgat $\gamma$ *aims at* $q$ if $\gamma$ is minimizing and $$d_g(p, q) = d_g(p, \gamma(b)) + d_g(\gamma(b), q). $$
**Prop:** Suppose $(M,g )$ is a connected Riemannian manifold, and there is a point $p\in M$ such that $\exp_p$ is defined on the whole tangent space $T_p M$.
- Given any other $q\in M$, there is a minimizing geodesic segment from $p$ to $q$.
- $M$ is a complete metric space. 

**Hopf-Rinow Theorem:** A connecte Riemannian manifold is metrically complete iff it is geodesicaly complete.

**Note:** A connected Riemannian manifold is simply said to be *complete* if it is either geodesically complete or metrically complete. 

**Cor:** If $M$ is a connected Riemannian manifold and there exists a point $p\in M$ such that the restricted exponential map $\exp_p$ is defined on all of $T_p M$, then $M$ is complete.

**Cor:** If $M$ is complete, connected Riemannian manifold, then any two points in $M$ can be joined by a minimizing geodesic segment.

**Cor:** If $M$ is a compact Riemannian manifold, then every maximal geodesic in $M$ is defined for all time. 

**Th:** Suppose $(\widetilde M, \tilde g)$ and $(M, g)$ are connected Riemannian manifolds with $\widetilde M$ complete, and ${\pi: \widetilde M\to M}$ is a local isometry. Then $M$ is complete and $\pi$ is a Riemannian covering map.

**Cor:** Suppose $\widetilde M$ and $M$ are connected Riemannian manifolds, and $\pi: \widetilde M\to M$ is a Riemannian covering map. Then $M$ is complete iff $\widetilde M$ is complete. 

**Prop:** Suppose $(M, g)$ is a complete, connected Riemannian manifold, and $p, q\in M$. every path-homotopy class of paths from $p$ to $q$ contains a geodesic segment $\gamma$ that minimizes length among all admissible curves in the same path-homotopy class. 

**Prop:** Suppose $(M, g)$ is a complete, connected Riemannian manifold, $S\subseteq M$ is closed subset, and $f:M \to \Bbb R$ is a continuous function such that $f^{-1}\{0\} = S$ and $f$ is smooth with unit gradient on $M \setminus S$. Then $f(x) = d_g(x, S)$ for all $x\in M$. 

**Def:** A curve $\gamma:[0, b) \to M$, with $0\le b <\infty$, is siad to *diverge to infinity* if for every compact set $K \subseteq M$, there is a time $T\in [0, b)$ such that $\gamma(t)\notin K$ for $t >T$. In the context of the one-point compactifications, this means that $\gamma(t)$ converges to the point at infinty in the [[Alexandroff compactification|one-point compactifaction]] of $M$ as $t\to b^-$ . 

**Prop:** Let $(M, g)$ be a connected Riemannian manifold is complete iff every regular curve that diverges to infinity has infinite length. 

**Prop:** Suppose $(M, g)$ is a connected Riemannian manifold, $P\subseteq M$ is a connected embedded submanifold, and $\hat g$ is the induced Riemannian metric on $P$. We know the folliwing.
- $d_\hat g(p, q) \ge d_g(p, q)$ for $p, q\in P$.
- If $(M, g)$ is complete and $P$ is closed in $M$, the $(P, \hat g)$ is complete.
- It is possible for $P$ not be closed in $M$, but still be a complete embedded submanifold, contrary to metric spaces.

**Prop:** Let $(M, g)$ be a connected Riemannian manifold.
- Suppose there exists $\delta>0$ such that for each $p\in M$, every maximal unit-speed geodesic starting at $p$ is defined at least on an interval of the form $(-\delta, \delta)$. Then $M$ is complete.
- If $M$ has a positive or infinite [[Normal Neighbourhoods on Riemannian Manifolds#^dc2f8d|injectivity radius]], then it is complete.
- If $M$ is [[Homogeneous Riemannian Manifolds|homogeneous]], then it is complete. 

**Prop:** Let $(M, g)$ be a connected Riemannian manifold.
- $M$ is complete iff the compact subsets of $M$ are exactly the closed and bounded ones. This is also known as to say that $M$ is complete iff $M$ has the [[Proper Metric Spaces|Heine-Borel property]].
- $M$ is compact iff it is complete and bounded.

**Def:** Let $M$ be a smooth manifolds with a connection in $TM$. We define a *ray* in $M$ to be a geodesic $\gamma$ whose domain is $[0, \infty)$, and such that the restriction of $\gamma$ to $[0, b]$ is minimizing for every $b>0$. 

**Prop:** Let $(M, g)$ be a complete connected, noncompact Riemannian manifold. For each $p\in M$ there is a ray in $M$ starting at $p$. 