---
tags:
  - RiemannianGeometry
aliases:
  - Pseudo-Riemannian Manifolds
---
Subjects: [[Differential Geometry]], [[Riemannian Geometry]]
Links: [[Riemannian Metrics on Smooth Manifolds]], [[Bilinear Forms]], [[Riemannian Submanifolds]], [[Tangent Distributions and Involutivity on Smooth Manifolds]], [[The Tangent-Cotangent Bundle Isomorphism for Riemannian Manifolds]]

A symmetric $2$-tensor $g$ on a vector space $V$ is said to be *nondegenerate* if the linear map $\hat g: V \to V^*$ defined by $\hat g(v)(w) = g(v, w)$ is an isomorphism, or equivalently, if for every nonzero $v\in V$ there exists $w\in V$ such that $g(v, w) \neq 0$.

Just as any inner product can be transformed to the Euclidean one by switching to an orthonormal basis, every nondegenerate symmetric $2$-tensor can be transformed by a change of basis to one whose matrix is diagonal with all entries equal to $\pm 1$. The number $r$ and $s$ of positive and negative diagonal entries, respectively, are independent of the choice of basis, a fact known as [[Bilinear Forms#Sylvester’s Law of Inertia|Sylvester's law of intertia]]. The ordered pair $(r,s)$, called the *signature of $g$*, is an invariant of $g$.

**Def:** Suppose $M$ is a smooth manifold. A *pseudo-Riemannian metric on $M$* is a smooth symmetric $2$-tensor field $g$ that is nondegenerate at each point of $M$, and with the same signature everywhere. 

Every Riemannian metric is a pseudo-Riemannian metric. 

**Prop:** Let $(M, g)$ be a pseudo-Riemannian manifold. For each $p\in M$, there exists a smooth orthonormal frame on a neighbourhood of $p$ in $M$. 

**Prop:** Suppose $(M_1, g_1)$ and $(M_2, g_2)$ are pseudo-Riemannian manifolds of signatures $(r_1, s_1)$ and $(r_2, s_2)$, respectively. Then $(M_1\times M_2, g_1\oplus g_2)$ is a pseudo-Riemannian manifold of signature $(r_1+r_2, s_1+s_2)$. 

For nonnegative integers $r$ and $s$, we define the *psuedo-Euclidean space of signature $(r, s)$* denoted by $\Bbb R^{r,s}$, with standard coordinates denoted $(x^1,\dots, x^r, y^1,\dots, y^s)$, and with the psuedo-Riemannian metric $\bar q^{(r,s)}$ defined by $$\bar q^{(r,s)} := \sum_{i = 1}^r (dx^i)^2 - \sum_{i = 1}^ s (dy^i)^2.$$
By far the most important pseudo-Riemannian metrics are the *Lorentz metrics* which are pseudo-Riemannian metrics of index $1$, and thus signature $(r, 1)$. Some authors, specially in physics, prefer the signature $(1, r)$; either one can be converted to each other by multiplying the metric by $-1$, so there is no significant difference. 

The psuedo-Euclidean metric $\bar q^{(r, 1)}$ is a Lorentz metric called the *Minkowski metric*, and the Lorentz manifold $\Bbb R^{r, 1}$ is called *$(r+1)$-dimensional Minkowski space.* if we denote standard coordinates on $\Bbb R^{r, 1}$ by $(x^1,\dots, x^r, y)$, the the Minkowksi metric is given by $$\bar q^{(r,1)} := \sum_{i = 1}^r (dx^i)^2 - (dy)^2. $$
**Th:** A smooth manifold $M$ admits a Lorentz metric iff it admits a rank-$1$ [[Tangent Distributions and Involutivity on Smooth Manifolds|tangent distribution]], i.e. a rank-$1$ subbundle of $TM$. 

$(*)$ **Th:** Evey noncompact connected smooth manifold admits a Lorentz metric.

$(*)$ **Th:** A compact connected smooth manifold admits a Lorentz metric iff its Euler characteristic is zero. 

# Pseudo-Riemannian Submanifolds

The theory of submanifolds is only slightly more complicated in the pseudo-Riemannian case.

**Def:** If $(\widetilde M, \tilde g)$ is a pseudo-Riemannian manifold, a smooth submanifold $\iota: M \hookrightarrow \widetilde M$ is called a *pseudo-Riemannian manifold of $\widetilde M$* if $\iota^* \tilde g$ is a nondegenerate with constant signature. If this is the case, we always consider $M$ to be endowed with the induced pseudo-Riemannian metric $\iota^*\tilde g$. In the special case in which $\iota^*\tilde g$ is positive definite, $M$ is called a *Riemannian submanifold. *

The nondegeneracy hypothesis is not automatically satisfied and must be checked.

For hypersurfaces, the nondegeneracy condition is easy to check. If $M\subseteq \widetilde M$ is a smooth submanifold and $p\in M$, then a vector $v\in T_p \widetilde M$ is said to be *normal to $M$* if $\langle v, x\rangle = 0$ for all $x\in T_pM$, just as in the Riemannian case. The space of all normal vectors is a subspace of $T_p\widetilde M$ denoted by $N_p M$.

**Prop:** Suppose $(\widetilde M, \tilde g)$ is a pseudo-Riemannian manifold of signature $(r, s)$. Let $M$ be a smooth hypersurface in $\widetilde M$, and let $\iota: M\hookrightarrow \widetilde M$ be the inclusion map. Then the pullback tensor field $\iota^*\widetilde g$ is nondegenerate iff $\tilde g(v, v)\neq 0$ for every $p\in M$ and every nonzero normal vector $v\in N_p M$. If $\tilde g(v, v) < 0$ for every nonzero normal vector to $M$, then $M$ is a pseudo-Riemannian submanifold of signature $(r-1, s)$; and if $\tilde g(v,v)< 0$ for every such vector, then $M$ is a pseudo-Riemannian submanifold of signature $(r, s-1)$. 

**Def:** If $(M, g)$ is a pseudo-Riemannian manifold and $f\in \mathcal C^\infty(M)$, then the *gradient of $f$* is defined as the smooth vector field $\text{grad }f := (df)^\sharp$ just as in the Riemannian case.

**Cor:** Suppose $(\widetilde M, \tilde g)$ is a ps$eudo-Riemannian manifold of signature $(r, s)$, $f\in \mathcal C^\infty(\widetilde M$), and $M := f^{-1}\{c\}$ for some $c\in \Bbb R$. if $\tilde g(\text{grad }f, \text{grad }f) >0$ everywhere on $M$, then $M$ is an embedded pseudo-Riemannian submanifold of $\widetilde M$ of signature $(r-1, s)$; and if $\tilde g(\text{grad }f, \text{grad }f)< 0$ everywhere on $M$, then $M$ is an embedded pseudo-Riemannian submanifold $\widetilde M$ of signature $(r,s-1)$. In either case, $\text{grad }f$ is everywhere normal to $M$. 

**Prop:** Suppose $(\widetilde M, \tilde g)$ is a pseudo-Riemannian manifold, and $M\subseteq\widetilde M$ is an embedded pseudo-Riemannian or Riemannian manifold. For each $p\in M$, there exists a smooth orthonormal frame on a neighbourhood of $p$ in $\widetilde M$ that is adapted to $M$. 

**Cor (Normal Bundle to a Pseudo-Riemannian Submanifold):** Suppose $(\widetilde M, \tilde g)$ is a pseudo-Riemannian manifold, and $M\subseteq \widetilde M$ is an embedded pseudo-Riemannian or Riemannian manifold. The set of vectors to $M$ is a smooth vector subbundle of $T\widetilde M|_M$, called the *normal bundle to $M$*. 