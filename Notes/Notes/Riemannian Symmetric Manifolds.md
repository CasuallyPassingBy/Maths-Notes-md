---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Homogeneous Riemannian Manifolds]]

**Def:** If $(M, g)$ is a Riemannian manifold and $p\in M$, a *point reflection at* $p$ is an isometry $\varphi: M \to M$ that fixes $p$ and satisfies $d\varphi_p = -\text{Id}: T_p M \to T_p M$. A Riemannian manifold $(M, g)$ is called a *Riemannian symmetric space* if it is connected and for each $p\in M$ there exists a point reflection at $p$. 

More generally, $(M, g)$ is called a *Riemannian locally symmetric space* if for each $p\in M$ has a neighbourhood $U$ on which there exists an isometry $\varphi: U\to M$ that is a point reflection at $p$. 

Every Riemannian symmetric space is Riemannian locally symmetric.

**Lemma:** If $(M, g)$ is a connected homogeneous Riemannian manifold that possesses a point reflection at one point, then it is symmetric.

**Examples:**
- Every frame-homogeneous Riemannian manifold is a symmetric space.
- If $G$ is a connected Lie group with a bi-invariant metric $g$, then  $(G, g)$ is a symmetric space.
- The complex projective spaces and the Grassmanann manifold are all Riemannian symmetric spaces. 
- Every finite product of Riemannian symmetric spaces is easily seen to be symmetric. 

**Def:** A Riemannian symmetric space is said to be *irreducible* if it is not isometric to a product of positive-dimensional symmetric spaces. 