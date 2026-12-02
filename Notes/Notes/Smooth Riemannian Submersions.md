---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Riemannian Metrics on Smooth Manifolds|Riemannian Manifolds]], [[Submersions, Immersions and Local Diffeomorphism of Smooth Manifolds]], [[Vector Fields on Smooth Manifolds]], [[Smooth Covering Maps]]

**Def:** Suppose $\widetilde M$ and $M$ are smooth manifolds, $\pi: \widetilde M\to M$ is a smooth submersion, and $\tilde g$ is a Riemannian metric on $\widetilde M$. By the submersion level set theorem, each fiber $\widetilde M_y :=\pi^{-1}\{y\}$ is a properly embedded smooth submanifold of $\widetilde M$. At each $x\in \widetilde M$, we define two subspaces of the tangent space $T_x \widetilde M$ as follows: the *vertical tangent space at $x$* is $$V_x := \ker d\pi_x = T_x(\widetilde M_{\pi(x)}), $$and the *horizontal tangent space at $x$* is its orthogonal complement $$H_x := (V_x )^\bot .$$
We see that $T_x\widetilde M = H_x \oplus V_x$. While $V_x$ is well defined for every submersion independent of metric, $H_x$ definitions relies on the metric, and so if the metric changes, then so $H_x$.

A vector field on $\widetilde M$ is said to be a*horizontal vector field* if its value at each point lies in the horizontal space at that point; a *vertical vector field* is defined similarly. Given a vector field $X$ on $M$, a vector field $\widetilde X$ on $\widetilde M$ is called a *horizontal lift of $X$* if $\widetilde X$ is horizontal and $\pi$-related to $X.$

**Prop:** Let $\widetilde M$ and $M$ be smooth manifolds, let $\pi: \widetilde M\to M$ be a smooth submersion, and let $\tilde g$ be the Riemannian metric on $\widetilde M$.
- Every smooth vector field $W$ on $\widetilde M$ can be expressed uniquely in the form $W = W^H + W^V$, where $W^H$ is horizontal, $W^V$ is vertical, and both $W^H$ and $W^V$ are smooth.
- Every smooth vector field on $M$ has a unique smooth horizontal lift to $\widetilde M$.
- For every $x\in \widetilde M$ and $v\in H_x$, there is a vector field $X\in \mathfrak X(M)$ whose horizontal lift $\widetilde X$ satisfies $\widetilde X_x = v$. 

**Obs:** Let us note that not every horizontal vector field on $\widetilde M$ is a horizontal lift. 

**Def:** Suppose $(\widetilde M, \tilde g)$ and $(M, g)$ are Riemannian manifolds, and $\pi:\widetilde M\to M$ is a smooth submersion. Then $\pi$ is said to be a *Riemannian submersion* if for each $x\in \widetilde M$, the differential $d\pi_x$ restricts to a linear isometry from $H_x$ onto $T_{\pi(x)}M$. In other words, ${\tilde g_x(v, w) = g_{\pi(x)} (d\pi_x(v), d\pi_x(w))}$ whenever $v, w\in H_x$. 

**Examples:**
- If $M$ and $N$ are Riemannian manifolds and $M\times N$ is endowed with the product metric, then both projections $\pi_M: M \times N \to M$ and $\pi:M\times N\to N$ are Riemannian submersions.
- If $M\times_f N$ is a warped product manifold, then the projection $\pi_M: M\times N\to M$ is a Riemannian submersion, but $\pi_n$ typically is not.

**Def:** Suppose $\pi:\widetilde M\to M$ is a smooth surjective submersion, and $G$ is a group action on $\widetilde M$. We say that the action is *vertical* if every element $g\in G$ takes each fibre to itself, meaning that $\pi(g\cdot p) =\pi(p)$ for all $p\in\widetilde M$. The action is *transitive on fibres* if for each $p, q\in\widetilde M$ such that $\pi(p) = \pi(q)$, there exists $g\in G$ such that $g\cdot p =q$. 

**Def:** If in addition, $\widetilde M$ is endowed with a Riemannian metric, the action is said to be an *isometric action* or an *action by isometries*, and the metric is said to be *invariant undrr $G$*, if the map ${x\mapsto g\cdot x}$ is an isometry for each $g\in G$. In that case, provided that the action is [[Covering Space Actions#^5f3b41|effective]], so that different elements of $G$ define different isometries of $\widetilde M$, we can identify $G$ with a subgroup of $\text{Iso}(\widetilde M, g)$. Since an isometry is, in particular, a diffeomorphism, every isomtric action is an action by diffeomorphism.

**Th:** Let $(\widetilde M, \tilde g)$ be a Riemannian manifold, let $\pi: \widetilde M\to M$ be a surjective smooth submersions, and let $G$ be a group action on $\widetilde M$. If the action is isometric, vertical, and transitive on fibres, then there's is a unique Riemannian metric on $M$ such that $\pi$ is a Riemannian submersion. 

**Cor:** Suppose $(\widetilde M, \tilde g)$ is a Riemannian manifold, and $G$ is a Lie group acting smoothly, freely, properly, and isometrically on $\widetilde M$. Then the orbit space $M = \widetilde M/ G$ has a unique smooth structure and Riemannian metric on such that $\pi$ is a Riemannian submersion. 

**Prop:** Suppose $\pi: (\widetilde M, \tilde g)\to (M, g)$ is a Riemannian submersion. If $Z$ is any vector field on $M$, we let $\widetilde Z$ denote its horizontal lift to $\widetilde M$. The following statements are true for any ${X, Y\in {\frak X}(M)}$.
- $\langle \widetilde X, \widetilde Y\rangle_{\tilde g} = \langle X, Y\rangle_g \circ \pi$, where we think of them it as a function from $\widetilde M \to \Bbb R$.
- $[\widetilde X, \widetilde Y]^H = \widetilde{[X, Y]}$.
- $[\widetilde X, W]$ is vertical if $W\in {\frak X}(\widetilde M)$ is vertical. 

## Riemannian Coverings

**Def:** Suppose $(\widetilde M, \tilde g)$ and $(M, g)$ are Riemannian manifolds. A smooth covering map ${\pi: \widetilde M\to M}$ is called a *Riemannian covering* if it is local isometry.

**Prop:** Suppose $\pi:\widetilde M \to M$ is a smooth normal covering map, and $\tilde g$ is any metric on $\widetilde M$ that is invariant under all covering automorphisms. Then there is a unique metric $g$ on $M$ such that $\pi$ is a Riemannian covering.

**Prop:** Suppose $(\widetilde M, \tilde g)$ is Riemannian manifold, and $\Gamma$ is a discrete Lie group acting smoothly, freely, properly, and isometrically on $\widetilde M$. Then $\widetilde M/\Gamma$ has a unique Riemannian metric such that the quotient map $\pi:\widetilde M \to \widetilde M/\Gamma$ is a normal Riemannian covering.

**Cor:** Suppose $(M, g)$ and $(\widetilde M, \tilde g)$ are connected Riemannian manifolds $\pi:\widetilde M \to M$ is a normal Riemannian covering map, and $\Gamma := \text{Aut}_\pi(\widetilde M)$. Then $M$ is isometric to $\widetilde M/\Gamma$. 

**Prop:** Let $(\widetilde M, \tilde g)$ be a simply connected Riemannian manifold, and suppose $\Gamma_1$ and $\Gamma_2$ are countable subgroups of $\text{Iso}(\widetilde M,\tilde g)$ acting smoothly, freely, amd properly on $M$, when endowed with the discrete topology. For $i = 1, 2$, let $M_i := \widetilde M/\Gamma_i$ and let $g_i$ be the Riemannian metric on $M_i$ that makes the quotient map $\pi_i: \widetilde M\to M_i$ a Riemannian covering. Then, the Riemannian manifolds $(M_1, g_1)$ and $(M_2, g_2)$ are isometric iff $\Gamma_1$ and $\Gamma_2$ are conjugate subgruops of $\text{Iso}(\widetilde M, \tilde g)$. 