---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Homogeneous Spaces]], [[Riemannian Metrics on Smooth Manifolds|Riemannian Manifolds]], [[Representations of Groups]], [[Group Actions]], [[Invariant Riemannian Metrics on Lie Groups]], [[Classification of Low Dimensional Manifolds]]

**Def:** Let $(M, g)$ be a Riemannian manifold. We say that $(M, g)$ is a *homogeneous Riemannian manifold* if $\text{Iso}(M, g)$ acts transitively on $M$, which is to say that for each pair of points ${p, q\in M}$, there is an isometry $\varphi: M\to M$ such that $\varphi(p) =q$. 

**Obs:** The isometry group does more than just act on $M$ itself. For every $\varphi\in\text{Iso}(M, g)$, the global differential $d\varphi$ maps $TM$ to itself and restricts to a linear isometry ${d\varphi_p: T_p M \to T_{\varphi(p)} M}$ for each $p\in M$. 

**Def:** Given a point $p\in M$, let $\text{Iso}_p(M)$ denote the isotropy subgroup at $p$, that is, the subgroup of $\text{Iso}(M, g)$ consisting of isometries that fix $p$. For each $\varphi\in \text{Iso}(M, g)$, the linear map ${d\varphi_p: T_p M \to T_p M}$, and the map $I_p: \text{Iso}_p(M, g)\to \text{GL}(T_p M)$ given $I_p(\varphi) = d\varphi_p$ is a representation of $\text{Iso}_p(M, g)$, called the *isotropy representation*. We say that $M$ is *isotropic at $p$* if the isotropy representation of $\text{Iso}_p(M, g)$ acts transitively on the set of unit vectors in $T_pM$. If $M$ is isotropic at every point, we say simply that $M$ is *isotropic.*

**Def:** There is an even stronger kind of symmetry than isotropy. Let $\text{FO}(M)$ denote the set of all orthonormal bases for all tangent spaces of $M$: $$\text{FO}(M) := \coprod_{p\in M}\{\text{orthonormal bases for }T_p M\}. $$There is an induced action of $\text{Iso}(M, g)$ on $\text{FO}(M)$, defined using the differential of an isometry $\varphi$ to push an orthonormal basis at $p$ forward to an orthonormal basis at $\varphi(p)$: $$\varphi\cdot (b_1,\dots, b_n) = (d\varphi_p(b_1), \dots, d\varphi_p(b_n)).  $$We say that $(M, g)$ is *frame-homogeneous* if this induced action is transitive on $\text{FO}(M)$, or, in other words, if for all $p, q\in M$ and choices of orthonormal bases at $p$ and $q$, there is a symmetric taking $p$ to $q$ and the chosen basis at $p$ to the one at $q$. 

**Note:** Some authors use the term *isotropic* to refer to the property we have called frame-homogeneous.

**Prop:** Let $(M, g)$ be a Riemannian manifold.
- If $M$ is isotropic at one point and it is homogeneous, then it is isotropic.
- If $M$ is frame-homogeneous, then it is homogeneous and isotropic. 

A homogeneous Riemannian manifold looks geometrically the same at every point, while an isotropic one looks the same in every direction. It turns out that an isotropic Riemannian manifold is automatically homogeneous.

The model Riemannian manifolds are:
- [[Rn|Euclidean Spaces]]
- [[Spheres in Rn]]
- [[Hyperbolic Spaces]]
These spaces are frame-homogeneous.

**Prop:** If $(M, g)$ is a homogeneous connected Riemannian manifold, then $M$ is [[Complete Riemannian Manifolds|complete]]. 

# Other Homogeneous Riemannian Manifolds

**Existence of Invariant Metrics on Homogeneous Spaces:** Suppose $G$ is a Lie group and $M$ is a homogeneous $G$-space. Let $p_0$ be a point in $M$, and let $I_{p_0}: G_{p_0}\to \text{GL}(T_{p_0} M)$ denote the isotropy representation at $p_0$. There exists a $G$-invariant Riemannian metric on $M$ iff $I_{p_0}[G_{p_0}]$ has compact closure on $\text{GL}(T_{p_0} M)$. 

**Cor:** If a Lie group $G$ acts smoothly and transitively on a smooth manifold $M$ with compact isotropy groups, then there exists a $G$-invariant Riemannian metric on $M$. 

## Locally Homogeneous Riemannian Manifolds

**Def:** A Riemannian manifold $(M, g)$ is said to be *locally homogeneous* if for every pair of points $p, q\in M$ there is a Riemannian isometry from a neighbourhood of $p$ to a neighbourhood of $q$ and takes $p$ to $q$. Similarly, we say that $(M, g)$ is *locally frame-homogeneous* if for every $p, q\in M$ and every pair of orthonormal bases $(v_i)$ for $T_p M$ and $(w_i)$ for $T_qM$, there is an isometry from a neighbourhood $p$ to a neighbourhood of $q$ that takes $p$ to $q$, and whose differential takes $v_i$ to $w_i$ for each $i$. 

**Obs:** Every homogeneous Riemannian manifold is locally homogeneous, and every frame-homogeneous one is locally frame-homogeneous. Every proper open subset of a homogeneous or frame-homogeneous Riemannian manifold is locally homogeneous or locally frame-homogeneous, respectively.

**Prop:** Suppose $(\widetilde M, \tilde g)$ is a homogeneous Riemannian manifold $(M, g)$ is Riemannian manifold, and $\pi: \widetilde M\to M$ is a Riemannian covering. Then $(M, g)$ is locally homogeneous. If $(\widetilde M, \tilde g)$ is frame-homogeneous, then $(M, g)$ is locally frame-homogeneous. 

**Uniformization of Compact Surfaces:** Every compact, connected smooth $2$-manifold admits a locally frame-homogeneous Riemannian metric, and a Riemannian covering by the Euclidean plane, hyperbolic plan, or round unit sphere.