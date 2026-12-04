---
tags:
  - RiemannianGeometry
---
1Subjects: [[Riemannian Geometry]]
Links: [[Affine Connections on Smooth Manifolds]], [[Riemannian Metrics on Smooth Manifolds|Riemannian Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]]

The Euclidean connection on $\Bbb R^n$ has a very nice property with repesct to the Euclidean metric: if satisfies the product rule $$\bar\nabla_X\langle Y, Z\rangle = \langle \bar\nabla_XY, Z\rangle + \langle Y,\bar\nabla_XZ\rangle, $$as you can verify easily by computing in terms of the standard basis. The Euclidean connection has the same property with respect to the pseudo-Euclidean metric on $\Bbb R^{r,s}$. 

**Obs:** It is almost immediate that the tangential connection on a Riemannian or pseudo-Riemannian submanifold satisfies the same product rule, if we now interpret all the vector fields as being tangent to $M$ and interpret the inner products as being taken with respect to the induced metric on $M$.

**Def:** Let $g$ be a Riemannian or pseudo-Riemannian metric on a smooth manifold $M$ (with or without boundary). A connection $\nabla$ on $TM$ is said to be *compatible with $g$*, or to be a *metric connection*, if it satisdies the following product rule for all $X, Y, Z\in {\frak X}(M)$: $$\nabla_X\langle Y, Z\rangle_g = \langle \nabla_XY, Z\rangle_g + \langle Y,\nabla_XZ\rangle_g,  $$
**Characterizations of Metric Connections:** Let $(M, g)$ be a Riemannian or pseudo-Riemannian manifold, with or without boundary, and let $\nabla$ be a connection on $TM$. The following conditions are equivalent.
- $\nabla$ is compatible with $g$: $\nabla_X\langle Y, Z\rangle_g = \langle \nabla_XY, Z\rangle_g + \langle Y,\nabla_XZ\rangle_g.$
- $g$ is parallel with respect to $\nabla$: $\nabla g = 0$.
- In terms of any smooth local frame $(E_i)$, the connection coefficients of $\nabla$ satisfy $$\Gamma^l_{ki} g_{lj} + \Gamma^l_{kj}g_{il} = E_k(g_{ij}). $$
- If $V, W$ are smooth vector fields along any smooth curve $\gamma$, then$$\frac{d}{dt}\langle V, W\rangle_g = \langle D_t V, W\rangle_g+ \langle V, D_tW\rangle_g. $$
- If $V, W$ are parallel vectors along a smooth curve $\gamma$ in $M$, then $\langle V, W\rangle_g$ is constant along $\gamma$. 
- Given any smooth curve $\gamma$ in $M$, every parallel transport along $\gamma$ is a linear isometry.
- Given any smooth curve $\gamma$ in $M$, every orthonormal basis at a point of $\gamma$ can be extended to a parallel orthonormal frame along $\gamma$.

**Prop:** Let $\nabla$ be a connection on the tangent bundle of a Riemannian manifold $(M, g)$. We know that $\nabla$ is compatible with $g$ iff the connection $1$-forms ${\omega_i}^j$ with respect to each local frame $(E_i)$ satisfy$$g_{jk}{\omega_i}^k + g_{ik}{\omega_j}^k = dg_{ij}.$$This implies that with respect to every local orthonormal frame, the matrix $({\omega_i}^j)$ is skew-symmetric. 

**Cor:** Suppose $(M, g)$ is a Riemannian or pseudo-Riemannian manifold with or without boundary, $\nabla$ is a metric connection on $M$, and $\gamma:I\to M$ is a smooth curve.
- $\|\gamma'(t)\|_g$ is constant iff $D_t\gamma'(t)$ is orthogonal to $\gamma'(t)$ for all $t\in I$.
- If $\gamma$ is a geodesic, then $\|\gamma'(t)\|_g$ is constant.

**Prop:** If $M$ is an embedded Riemannian or pseudo-Riemannian submanifold of $\Bbb R^n$ or $\Bbb R^{r,s}$, the tangential connection on $M$ is compatible with the induced Riemannian or psuedo-Riemannian metric.

**Prop:** If $M$ is an embeded Riemannian or pseudo-Riemannian submanifold of a Euclidean or psuedo-Euclidean space, then the tangential connection on $M$ is symmetric. 

**The Fundamental Theorem of Riemannian Geometry:** Let $(M, g)$ be a Riemannian or pseudo-Riemannian manifold, with or without boundary. There exists a unique connection $\nabla$ on $TM$ that is compatible with $g$ and symmetric. It is called the *Levi-Civita connection of $g$*, or also, when $g$ is positive definite, the *Riemannian connection*. 

**Cor (Formulas for the Levi-Civita Connection):** Let $(M, g)$ be a Riemannian or psuedo-Riemannian manifold, with or without boundary, and let $\nabla$ be its Levi-Civita connection.
- In terms of vector fields: If $X, Y, Z$ are smooth vector fields on $M$, then $$\langle \nabla_X Y, Z\rangle = \frac12(X \langle Y, Z\rangle + Y\langle Z, X\rangle - Z\langle X, Y\rangle - \langle Y, [X, Z]\rangle- \langle Z,[Y, X]\rangle+\langle X, [Z, Y]\rangle )-$$This is known as *Koszul's formula*.
- In coordinates: In any smooth coordinate chart for $M$, the coefficients of the Levi-Civita connection are given by $$\Gamma^k_{ij} = \frac12 g^{kl}(\partial_ i g_{jl} + \partial_j g_{il} - \partial_l g_{ij}).$$
- In a local frame: Let $(E_i)$ be a smooth local frame on an open subset $U\subseteq M$, and let ${c^l_{ij}:U\to \Bbb R}$ be the $n^3$ smooth functions defined by$$[E_i, E_j] = c^k_{ij} E_k. $$Then the coefficients of the Levi-Civita connection in this frame are $$\Gamma^k_{ij}= \frac12g^{kl}(E_i g_{jl} + E_j g_{il} - E_lg_{ij} - g_{jm} c ^m_{il} - g_{lm} c^m_{ji} + g_{im}c^m_{lj}).$$
- In a local orthonormal frame: If $g$ is Riemannian, $(E_i)$ is a smooth local orthonormal frame, and the function $c^k_{ij}$ are defined just like above, then $$\Gamma^k_{ij} = \frac12(c^k_{ij} - c^j_{ik}- c^i_{jk}).$$
**Prop:** Let $(M, g)$ be a Riemannian or psuedo-Riemannian manifold, and let $\nabla$ be its Levi-Civita connection. Suppose $\widetilde \nabla$ is another connection on $TM$, and $D$ is the difference tensor between $\nabla$ and $\widetilde\nabla$. Let $D^\flat$ denote the covariant $3$-tensor field defined by ${D^\flat(X,Y, X) := \langle D(X, Y), Z\rangle_g.}$ Then $\widetilde\nabla$ is compatible with $g$ iff $D^\flat$ is antisymmetric in the last two arguments: $D^\flat(X, Y, Z) = -D^\flat(X, Z, Y)$. 

**Def:** Let $M$ be a Riemannian or pseudo-Riemannian manifold, with its Levi-Civita connection. Geodesics with respect to this connection are called *Riemannian*, or *pseudo-Riemannian*, *geodesics*, or simply geodesics as long as there is no risk of confusion. The connection coefficients $\Gamma^k_{ij}$ of the Levi-Civita connection in coordinates $$\Gamma^k_{ij} = \frac12 g^{kl}(\partial_ i g_{jl} + \partial_j g_{il} - \partial_l g_{ij}), $$are called the *Christoffel symbols* of $g$.



**Prop:**
- The Levi-Civita connection on a (psuedo-)Euclidean space is equal to the Euclidean connection.
- Suppose $M$ is an embedded (psuedo-)Riemannian submanifold of a (psuedo-)Euclidean space. Then the Levi-Civita connection on $M$ is equal to the tangetial connection $\nabla^\top$.

**The Naturality of the Levi-Civita Connection:** Suppose $(M, g)$ and $(\widetilde M, \widetilde g)$ are Riemannian or pseudo-Riemannian manifolds with or without boundary, and let $\nabla$ denote the Levi-Civita connection of $g$ and $\widetilde \nabla$ that of $\widetilde g$. If $\varphi: M \to \widetilde M$ is an isometry, then $\varphi^*\widetilde \nabla = \nabla$. 

**Naturality of Geodesics:** Suppose $(M, g)$ and $(\widetilde M, \widetilde g)$ are Riemannian or pseudo-Riemannian manifolds with or without boundary, and $\varphi: M \to\widetilde M$ is a local isometry. If $\gamma$ is a geodesic in $M,$ then $\varphi\circ\gamma$ is a geodesic in $\widetilde M$. 

**Prop:** Suppose $M$ is an nonempty connected Riemannian $1$-manifold. If $M$ is noncompact, then it is isometric to an open interval in $\Bbb R$ with the Euclidean metric, while if it is compact, it is isometric to a circle $\Bbb S^1(R)$ with its induced metric for some $R>0$.

**Prop:** Suppose $(M, g)$ is a Riemannian or psuedo-Riemannian manifold. The connection induced on each tensor field by the Levi-Civita connection is compatible with the induced inner product on tensors, in the sense that$$X\langle F,G\rangle = \langle \nabla_X F, G\rangle + \langle F, \nabla_X G\rangle$$for every vector field $X$ and every pair of smooth tensor fields $F, G\in \Gamma\left(T^{(k, l)} TM\right)$.

**Prop:** Let $(M, g)$ be an oriented Riemannian manifold. The Riemannian volume form of $g$ is parallel with respect to the Levi-Civita connection.

**Prop:** The musical isomorphisms commute with the total covariant derivative operator: if $F$ is any smooth tensor field with a contravariant $i$th index position, and $\flat$ represents the operation of the lowering $i$ index, then $$\nabla(F^\flat) =(\nabla F)^\flat. $$Similarly, if $G$ has a covariant $i$th position and $\sharp$ denotes raising the $i$th index, then $$\nabla (G^\sharp) = (\nabla G)^\sharp. $$
**Prop:** Let $(M, g)$ be Riemannian or psuedo-Riemannian manifold and $p\in M$. Then every orthonormal $(b_1, \dots, b_n)$ for $T_p M$, there is a smooth orthonormal frame $(E_i)$ on a neighbourhood of $p$ such that $E_i|_p = b_i$ and $(\nabla E_i)_p = 0$ for each $i$.

**Prop:** Suppose $\pi: (\widetilde M, \tilde g)\to (M, g)$ is a Riemannian submersion. If $Z$ is any vector field on $M$, we let $\widetilde Z$ denote its horizontal lift to $\widetilde M$. Let $\widetilde \nabla$ and $\nabla$ denote the Levi-Civita connections of $\tilde g$ and $g$, repsectively. For any pair of vectors $X, Y\in {\frak X}(M)$, we have $$\widetilde\nabla_{\widetilde X}\widetilde Y = \widetilde{\nabla _X Y} + \frac12 [\widetilde X, \widetilde Y]^V. $$
**Prop:** Let $(M, g)$ be a Riemannian manifold.
- We see that the following formula holds for every $1$-forms $\eta\in\Omega^1(M)$: $$d\eta (X, Y) = (\nabla_X\eta)(Y) - (\nabla _Y\eta)(X) = -2 \text{Alt}(\nabla \eta)(X, Y). $$
- We can generalise this result to see that for an arbitrary $k$-form $\eta \in \Omega^k(M)$: $$d\eta =  (-1)^k(k+1)\text{Alt}(\nabla \eta),$$where $\text{Alt}$ denotes the alternation operator defined [[Exterior Algebra of Multicovectors|here]].

**Prop:** Suppose $(M, g)$ is a Riemannian manifold. For every vector field $X\in {\frak X}(M)$, we see that $\text{div }X$ can be written in terms of the [[Affine Connections on Smooth Manifolds#Covariant Derivaties of Tensor Bundles|total covariant derivative]] as $\text{div }X = \text{tr}(\nabla X)$, and if ${X = X^i E_i}$ in terms of some local frame, then $\text{div }X = {X^i}_{; i}$, where $\text{div }X$ is the [[Integration on Riemannian Manifolds#The Divergence Theorem|divergence]] of $X$. Additionally, if $u$ is a smooth function then the [[Laplacian Operator on Riemannian Manifolds|Laplacian operator]] is just $$\Delta u = - \text{tr}_g (\nabla^2 u) $$and in terms of any local frame, $$\Delta u = -g^{ij} u_{;ij} = -{u_{;i}}^i, $$where $\nabla^2 u$ is the [[Affine Connections on Smooth Manifolds#Second Covariant Derivatives|covariant Hessian]] of $u$.

**Prop:** Suppose $(M, g)$ is a compact Riemannian $n$-manifold without boundary and $u\in\mathcal C^\infty (M)$ an eigenfunction of $\Delta$ with eigenvalue of $\lambda\ge 0$. We see that $$\lambda \int_M \|\text{grad }u\|^2_g\, dV_g \le n \int_M \|\nabla^2u\|^2_g\, dV_g, $$where $\|\nabla^2u\|^2_g$ is the induced norm of the covariant Hessian.

**Def:** If $F$ is any smooth $k$-tensor field, we define the *divergence of $F$* by $$\text{div }F := \text{tr}_g (\nabla F), $$where the trace is taken on the last two indices of the $(k+1)$-tensor field $\nabla F$. 

**Prop:** If $F$ is a smooth $(k, l)$-tensor field and $G$ is a smooth $(k, l+1)$-tensor field on a Riemannian manifold $(M, g)$, then$$\text{div} (\langle F, G\rangle ) =  \langle \nabla F, G\rangle + \langle F, \text{div } G\rangle.$$
**Prop:**  If $F$ is a smooth $(k, l)$-tensor field and $G$ is a smooth $(k, l+1)$-tensor field on a compact Riemannian manifold $(M, g)$ with boundary, then $$\int_M \langle \nabla F, G \rangle\, dV_g = \int_{\partial M}\langle F \otimes N^\flat, G\rangle \, dV_\hat g - \int_M \langle F, \text{div }G\rangle\, dV_g,  $$where $N$ is the outward-pointing unit normal vector field along $\partial M$ and $\hat g$ is the induced Riemannian metric on $\partial M$. Which is the analogue of [[Integration on Riemannian Manifolds#^f8e0d9|integration by parts derived from the divergence theorem]]. 