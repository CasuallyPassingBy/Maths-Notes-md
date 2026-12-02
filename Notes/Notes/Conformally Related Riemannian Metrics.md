---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Riemannian Metrics on Smooth Manifolds|Riemannian Manifolds]], [[Conformal Maps]]

**Def:** Two metrics $g_1$ and $g_2$ on a manifold $M$ are said to be *conformally related*, or *pointwise conformal* or just *conformal*, to each other if there is a positive function $f\in \mathcal C^\infty(M)$ such that $g_2 = fg_1$. Given two Riemannian manifolds $(M, g)$ and $(\widetilde M, \tilde g)$, a diffeomorphism $\varphi: M \to\widetilde M$ is called a *conformal diffeomorphism*, or a c*onformal transformation*, if it pulls $\tilde g$ back to a metric that is conformal to $g$: $$\varphi^* \tilde g = fg \qquad \text{for some positive }f\in \mathcal C^\infty(M). $$Two Riemannian manifolds are said to be *conformally equivalent* if there is a conformal diffeomorphism between them.

A Riemannian manifold $(M, g)$ is said to be *locally conformally flat* if every point of $M$ has a neighbourhood that is equivalent to an open set in $(\Bbb R^n .\bar g)$

**Prop:** The following statements highlight how the comformality equivalence is an equivalence relation.
- For every smooth manifold $M$, conformality is an equivalence relation on the set of all Riemannian metrics on $M$. 
- Conformal equivalence is an equivalence relation on the class of all Riemannian manifolds. 

**Prop:** Two Riemannian metrics $g_1$ and $g_2$ are conformal iff they define the same angles but not necessarily the same lengths, and that a diffeomorphism is a conformal equivalence iff it preserves angles. 