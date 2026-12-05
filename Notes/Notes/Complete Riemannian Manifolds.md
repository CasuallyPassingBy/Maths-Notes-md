---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Geodesics and Parallel Transport on Smooth Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[Complete Metric Spaces]], [[Smooth Riemannian Submersions]], [[Local Distance Functions on Riemannian Manifolds]]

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

**Prop:** Suppose $(M, g)$ is a connected Riemannian manifold, $P\subseteq M$ is a connected embedded submanifold, and $\hat g$ is the induced Riemannian metric on $P$. We know the folliwing.
- $d_\hat g(p, q) \ge d_g(p, q)$ for $p, q\in P$.
- If $(M, g)$ is complete and $P$ is closed in $M$, the $(P, \hat g)$ is complete.
- It is possible for $P$ not be closed in $M$, but still be a complete embedded submanifold, contrary to metric spaces.

**Prop:** Let $(M, g)$ be a connected Riemannian manifold.
- Suppose there exists $\delta>0$ such that for each $p\in M$, every maximal unit-speed geodesic starting at $p$ is defined at least on an interval of the form $(-\delta, \delta)$. Then $M$ is complete.
- If $M$ has a positive or infinite [[Normal Neighbourhoods on Riemannian Manifolds#^dc2f8d|injectivity radius]], then it is complete.
- If $M$ is [[Homogeneous Riemannian Manifolds|homogeneous]], then it is complete. 

**Prop:** Let $(M, g)$ be a connected Riemannian manifold.
- $M$ is complete iff the compact subsets of $M$ are exactly the closed and bounded ones.
- $M$ is compact iff it is complete and bounded.