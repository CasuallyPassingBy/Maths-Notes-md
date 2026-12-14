---
tags:
  - RiemannianGeometry
aliases:
  - Riemannian Manifolds
---
Subjects: [[Differential Geometry]], [[Riemannian Geometry]]
Links: [[Tangent-Cotangent Tensor Bundles of a Smooth Manifold]], [[Correlations, Musical Isomorphisms]], [[Embedded Smooth Submanifolds]], [[Local and Global Sections of Vector Bundles]]

**Def:** Let $M$ be a smooth manifold with or without boundary. A *Riemannian metric on $M$* is a smooth symmetric covariant $2$-tensor field on $M$ that is positive definite at each point. A *Riemannian manifold* is a pair $(M, g)$, where $M$ is a smooth manifold and $g$ is a Riemannian metric on $M$. A *Riemannian manifold with boundary* is defined similarly.

If $g$ is a Riemannian metric on $M$, then for each $p\in M$, the $2$-tensor $g_p$ is an inner product on $T_p M$. Because of this we use the notation $\langle v, w\rangle_g$ to denote the real number $g_p(v, w)$ for $v, w\in T_p M$.

In any smooth local coordinates $(x^i)$, a Riemannian metric can be written as  $$g = g_{ij} dx^i \otimes dx^j,$$but we can make use of the symmetric product to get $$g = g_{ij} dx^i \otimes  dx^j = g_{ij} dx^i dx^j. $$
**Def:** The simplex example of a Riemannian metric is the *Euclidean metric* $\bar g$ on $\Bbb R^n$, given in standard coordinates by $$\bar g = \delta_{ij} dx^i dx^j $$

**Def:** If $(M_1, g_1)$ and $(M_2, g_2)$ are Riemannian manifolds, then product $M_1 \times M_2$ has a natural Riemannian metric $g = g_1 \oplus g_2$, called the *product metric*, defined by $$g(X_1 + X_2, Y_1 + Y_2) := g_1(X_1, Y_1) + g_2(X_2, Y_2),$$where $X_i, Y_i \in T_{p_i} M_i$, under the natural identification $T_{(p_1, p_2)}(M_1 \times M_2) = T_{p_1} M_1 \times T_{p_2} M_2$. 

**Existence of Riemannian Metrics:** Every smooth manifold with or without boundary admits a Riemannian metric.

We have a few of the geometric constructions that can be defined on a Riemannian manifold $(M, g)$ with or without boundary.
- The *length* or *norm* of a tangent vector $v\in T_p M$ is defined to be $$|v|_g := \langle v, v\rangle_g^{1/2} = g_p(v, v)^{1/2}. $$
- The *angle* between two nonzero tangent vectors $v, w\in T_p M$ is the unique $\theta\in [0,\pi]$ satisfying $$\cos\theta = \frac{\langle v,w\rangle_g}{|v|_g |w|_g}. $$
- Tangent vectors $v, w\in T_p M$ are said to be *orthogonal* if $\langle v, w\rangle_g = 0$.

**Def:** Let $(M, g)$ be a an $n$-dimensional Riemannian manifold with or without boundary. We say that a local frame $(E_1,\dots, E_n)$ for $M$ on an open subset $U\subseteq M$ is an *orthonormal frame* if the vectors $(E_1|_p,\dots, E_n|_p)$ from an orthonormal basis for $T_p M$ at each point $p\in U$, or equivalently if $\langle E_i, E_j \rangle =\delta_{ij}$.

**Prop:** Suppose $(M, g)$ is a Riemannian manifold with or without boundary, and $(X_j)$ is a smooth local frame for $M$ over an open subset $U\subseteq M$. Then there is a smooth orthonormal frame $(E_i)$ over $U$ such that $\text{span}(E_1|_p,\dots, E_j|_p) = \text{span}(X_1|_p,\dots, X_j|_p)$ for each $j = 1,\dots, n$ and each $p\in U$. In particular for every $p\in M$, there is a smooth orthonormal frame $(E_i)$ defined on some neighborhood of $p$. 

**Existence of Local Orthonormal Frames:** Let $(M, g)$ be a Riemannian manifold with or without boundary. For each $p\in M$, there is a smooth orthonormal frame on a neighborhood of $p$. 

# Products

**Def:** If $(M_1, g_1)$ and $(M_2, g_2)$ are Riemannian manifolds, the product $M_1\times M_2$ has a natural Riemannian metric $g = g_1\oplus g_2$, called the product metric, defined by  $$g_{(p_1, p_2)}((v_1, v_2), (w_1, w_2)) = g_1|_{p_1} (v_1, w_1) + g_2|_{p_2}(v_2, w_2), $$where $(v_1, v_2)$ and $(w_1, w_2)$ are elements of $T_{p_1} M_1\oplus T_{p_2}M_2$. In terms of smooth local coordinates $(x^1,\dots, x^{n+m})$, the product metric has the local expression $g = g_{ij}dx^i dx^j$, where $(g_{ij})$ is the block diagonal matrix $$(g_{ij}) = \begin{pmatrix}
(g_1)_{ij} & 0 \\ 
0 & (g_2)_{ij} 
\end{pmatrix}$$

**Def:** If $(M_1, g_1)$ and $(M_2, g_2)$ are Riemannian manifolds, and $f: M_1\to (0,\infty)$ is strictly positive smooth function. The *warped product* $M_1\times_f M_2$ is the product manifold $M_1\times M_2$ endowed with the Riemannian metric $g = g_1\oplus f^2g_2$, defined by $$g_{(p_1, p_2)}((v_1, v_2), (w_1, w_2)) = g_1|_{p_1} (v_1, w_1) +f(p_1)^2 g_2|_{p_2}(v_2, w_2), $$where $(v_1, v_2)$ and $(w_1, w_2)$ are elements of $T_{p_1} M_1\oplus T_{p_2}M_2$.

**Examples:**
- With $f = 1$, the warped product $M_1\times_f M_2$ is just the space $M_1\times M_2$ with the product metric.
- Every surface or revolution can be expressd as a warped product. Let $H$ be the half-plane $\{(r, z)\mid r>0\}$, let $C\subseteq H$ be an embedded smooth $1$-dimensional submanifold, and let $S_C\subseteq\Bbb R^3$ denote the corresponding surface or revolution. Endow $C$ with the Riemannian metric induced from the Eucliedean metric on $H$, and let $\Bbb S^1$ be endowed with its standard round metric. let $f:C \to \Bbb R$ be the distance to the $z$ axi: $f(r, z) = r$. We see that $S_C$ is isometric to the warped product $C\times_f\Bbb S^1$. 


# Pullback Metrics

**Def:** Suppose $M$, $N$ are smooth manifolds with or without boundary, $g$ is a Riemannian metric on $N$, and $F: M \to N$ is smooth. The pullback $F^*g$ is a smooth $2$-tensor field on $M$. If it is positive definite, it is a Riemannian metric on $M$, called the *pullback metric* determined by $F$.

**Prop:** Suppose $F: M \to N$ is a smooth map and $g$ is a Riemannian metric on $N$. Then $F^*g$ is a Riemannian metric on $M$ iff $F$ is a smooth immersion. 

**Def:** If $(M, g)$ and $(\tilde M, \tilde g)$ are both Riemannian manifolds, a smooth map $\varphi: M \to \tilde M$ is called a *Riemannian isometry* if it is a diffeomorphism that satisfies $\varphi^*\tilde g = g$. Unwinding the definitions we see that it is equivalent to the requirement that $\varphi$ be a smooth bijection and each differential $d\varphi_p: T_pM \to T_{\varphi(p)} \widetilde M$ be a linear isometry.  ^beb089

More generally, $\varphi$ is called a *local isometry* if every point $p\in M$ has a neighborhood $U$ such that $\varphi|_U$ is an isometry of $U$ onto an open subset of $\tilde M$. 

**Obs:** If $(M, g)$ and $(\widetilde M, \widetilde g)$ are Riemannian manifolds of the same dimension, a smooth map ${\varphi: M \to\widetilde M}$ is a local isometry iff $\varphi^*\tilde g = g$. 

If there exists a Riemannian isometry between $(M, g)$ and $(\tilde M, \tilde g)$, we say that they are *isometric* as Riemannian manifolds. If each point of $M$ has a neighbourhood that is isometric to an open subset of $(\tilde M, \tilde g)$, then we say that $(M, g)$ is *locally isometric* to $(\tilde M, \tilde g)$. The study of properties of Riemannian manifolds that are invariant under (local or global) isometries is called *Riemannian geometry*.

A Riemannian $n$-manifold $(M, g)$ is said to be a *flat Riemannian manifold*, and $g$ is a *flat metric*, if $(M, g)$ is locally isometric $(\Bbb R^n,\bar g)$. 

**Def:** An isometry $\varphi: (M, g) \to (M, g)$ is called an *isometry* of $M$. the set of isometries of $M$ is a group, called the *isometry group* of $M$; it is denoted $\mathcal I(M)$ or $\text{Iso}(M)$ 

**Th:** Let $(M, g)$ be a Riemannian manifold. The following statements are equivalent:
- $g$ is flat. 
- Each point of $M$ is contained in the domain of a smooth coordinate chart in which $g$ has the coordinate representation $g = \delta_{ij} dx^i dx^j$. 
- Each point of $M$ is contained in the domain of a smooth coordinate chart in which the coordinate frame is orthonormal.
- Each point of $M$ is contained in the domain of a [[The Lie Derivative#Commuting Frames|commuting orthonormal frame]].

**Cor:** Every Riemannian $1$-manifold is flat. 

**Cor:** Let $\Bbb T^n := \Bbb S^1\times \dots \Bbb S^1\subseteq \Bbb C^n$, and let $g$ be the metric on $\Bbb T^n$ induced from the Euclidean metric on $\Bbb C^n$, then $g$ is flat. 

**Lemma:** Suppose $U, V\subseteq \Bbb R^n$ are connected open sets, $\varphi, \psi: U \to V$ are Riemannian isometries, and for some $p\in U$ they satisfy $\varphi(p) = \psi(p)$ and $d\varphi_p = d\psi_p$, then $\varphi = \psi$.

**Prop:** The set of maps from $\Bbb R^n$ to itself given by the action of $\text E(n)$, the [[Euclidean Group]], on $\Bbb R^n$ is the full group of Riemannian isometries of $(\Bbb R^n, \bar g)$. 