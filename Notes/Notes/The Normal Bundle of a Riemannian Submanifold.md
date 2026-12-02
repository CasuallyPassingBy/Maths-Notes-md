---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Fibre Bundles on Smooth Manifolds]], [[Riemannian Metrics on Smooth Manifolds]], [[The Tangent Bundle of a Smooth Manifold]], [[Riemannian Submanifolds]]

Suppose $(M, g)$ is an $n$-dimensional Riemannian manifold with or without boundary, and $S\subseteq M$ is a $k$-dimensional submanifold with or without boundary. Just as we did for submanifolds of $\Bbb R^n$, for any $p\in S$ we say that a vector $v\in T_p M$ is *normal to $S$* if $v$ is orthogonal to every vector in $T_p S$ with respect to the inner product $\langle \cdot, \cdot \rangle_g$. The *normal space to $S$ at $p$* is the subspace $N_p S \subseteq T_p M$ consisting of all vectors that are normal to $S$ at $p$, and the *normal bundle of $S$* is the subset $NS \subseteq TM$ consisting of the union of all the normal spaces at points of $S$. The projection $\pi_{NS}:NS \to S$ is defined as the restriction to $NS$ of $\pi: TM \to M.$ 
**The Normal Bundle to a Riemannian Submanifold:** Let $(M, g)$ be a Riemannian $n$-manifold with or without boundary. For any immersed $k$-dimensional submanifold $S\subseteq M$ with or without boundary, the normal bundle $NS$ is a smooth rank-$(n-k)$ subbundle of $TM|_S$. For each $p\in S$, there is a smooth frame for $NS$ on a neighbourhood of $p$ that is orthonormal with respect to $g$. 

**Def:** If $S\subseteq M$ is a Riemannian submanifold, we define the *normal bundle* to $S$ as $$NS := \coprod_{p\in S} N_p S. $$
**Existence of Adapated Orthonormal Frames:** Let $S\subseteq M$ be an embedded Riemannian submanifold of a Riemannian manifold $(M, g)$. For each $p\in  S$, there is a smooth adapted orthonormal frame on a neighbourhood $p$ in $M$. 

**Prop:** Suppose $(M, g)$ is an Riemannian manifold and $S\subseteq M$ an immersed $k$-dimensional manifold. The ambient tangent bundle $TM|_S$ is isomorphic to the Whitney sum $TS\oplus NS,$ where $NS \to S$ is the normal bundle.

**Prop:** If $\widetilde M$ is a Riemannian $m$-manifold and $M\subseteq \widetilde M$ is an immersed or embedded $n$-dimensional submanifold with or without boundary, then $NM$ is a smooth $(m-n)$ vector subbundle of the ambient tangent bundle $T\widetilde M|_M$. There are smooth bundle homomorphisms $$\pi^\top: T\widetilde M|_M \to TM, \qquad \pi^\bot: T\widetilde M|_M \to NM, $$called the *tangential* and *normal projections*, that for each $p\in M$ restrict to orthogonal projections from $T_p \widetilde M$ to $T_p M$ and $N_p M$, respectively. 

**Prop:** If $(M, g)$ is a smooth Riemannian manifold with boundary, the normal bundle to $\partial M$ is a smooth rank-$1$ vector bundle over $\partial M$, and there is a unique smooth outward-pointing unit normal vector field along all of $\partial M$.

**Def:** Suppose $\pi: N \to M$ is a smooth covering map. A *covering transformation*, or *[[Automorphism Group of a Covering Map|deck transformation]]* is a smooth map $\varphi: N \to N$ such that $\pi \circ \varphi = \pi$. If $g$ is Riemannian metric on $M$, then $h := \pi^* g$ is a Riemannian metric on $N$ that is invariant under all covering transformations. In this case $h$ is called a *covering metric*, and $\pi$ is called *Riemannian covering*. 

**Prop:** If $(M, g)$ is a Riemannian $n$-manifold with or without boundary, let $UM \subseteq TM$ be the subset $\{(x, v) \in TM \mid |v|_g = 1\}$, called the *unit tangent bundle of $M$*. Then  $UM$ is a smooth [[Fibre Bundles on Smooth Manifolds|fibre bundle]] over $M$ with model fibre $\Bbb S^{n-1}$. 