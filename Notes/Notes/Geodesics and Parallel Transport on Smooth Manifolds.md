---
tags:
  - DifferentialGeometry
---
Subjects: [[Differential Geometry]]
Links: [[Affine Connections on Smooth Manifolds]], [[The Tangent Bundle of a Smooth Manifold]]

# Vector And Tensor Fields along Curves

**Def:** Let $M$ be a smooth manifold with or without boundary. Given a smooth curve $\gamma:I\to M$, a *vector field along $\gamma$* is a continuous map $V: I\to TM$ such that $V(t)\in T_{\gamma(t)}M$ for every ${t\in I;}$ it is a *smooth vector field along $\gamma$* if it is smooth as a map from $I$ to $TM$. We let ${\frak X}(\gamma)$ denote the set of all smooth vector fields along $\gamma$. 

**Obs:** We see that ${\frak X}(\gamma)$ is a real vector space under pointwise vector addition and multiplication by constants, and it is a module over $\mathcal C^\infty(I)$ with multiplications defined pointwise $$(fX)(t) = f(t) X(t). $$
**Def:** Suppose $\gamma:I\to M$ is a smooth curve and $\widetilde V$ is a smooth vector field on an open subset of $M$ containing the image of $\gamma$. Define $V: I\to TM$ by setting $V(t) = \widetilde V_{\gamma(t)}$ for each $t\in I$. We see that $V$ is smooth. A smooth vector field along $\gamma$ is said to be *extendible* if there exists a smooth vector field $\widetilde V$ on a neighbourhood of the image of $\gamma$ that is relate to $V$ by $V = \widetilde V \circ \gamma$. 

**Prop:** Suppose $M$ is a smooth manifold with or without boundary, $I\subseteq \Bbb R$ is an interval, and $\gamma: I\to M$ is a smooth curve.
- For every $t_0\in I$ such that $\gamma' (t_0) \neq 0$, there is a connnected neighbourhood $J$ of $t_0\in I$ such that every smooth vector field along $\gamma|_J$ is extendible.
- If $I$ is an open interval or compact interval and $\gamma$ is a smooth embedding, then every smooth vector field along $\gamma$ is extendible.

More generally, a *tensor field along $\gamma$* is a continuous map $\sigma$ from $I$ to some tensor bundle $T^{(k,l)}TM$ such that $\sigma(t)\in T^{(k,l)}(T_\gamma(t)M)$ for each $t\in I$. It is a *smooth tensor field along $\gamma$* if it is a smooth map from $I$ to $T^{(k, l)}(TM)$, and it is *extendible* if thee is a smooth tensor field $\widetilde \sigma$ on a neighbourhoof of $\text{Im }\gamma$ such that $\sigma = \widetilde\sigma \circ \gamma$.

**Covariant Derivatives Along a Curve:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM$. For each smooth curve $\gamma:I \to M$, the connection determines a unique operator $$D_t: {\frak X}(\gamma) \to {\frak X}(\gamma), $$called the *covariant derivarive along $\gamma$,* satisfying the following properties.
- Linearity over $\Bbb R$: $$D_t(aV+bW) = aD_t V+ bD_t W, \qquad \text{for }a, b\in\Bbb R. $$
- Product rule:$$D_t(fV) = f'V + f D_tV \qquad \text{for }f\in\mathcal C^\infty(I). $$
- If $V\in {\frak X}(\gamma)$ is extendible, then for every extension $\widetilde V$ of $V$,$$D_t V(t) = \nabla_{\gamma'(t)}\widetilde V. $$
There is an analogous operator on the space of smooth tensor fields of any type along $\gamma$. We can choose a smooth local coordinates $(x^i)$ for $M$ in a neighbourhood $\gamma(t_0)$, then $$D_t V(t) = \left(\dot V^k(t) + \dot\gamma^i(t) V^j(t) \Gamma^k_{ij}(\gamma(t))\right) \left.\frac{\partial}{\partial x^k}\right|_{\gamma(t)}.$$

**Note:** The covariant derivative along a curve is sometimes called the *absolute derivative* sometimes in physics literature.

**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM,$ and let $p\in M$ and $v\in T_p M$. Suppose $Y$ and $\widetilde Y$ are two smooth vector fields that agree at points in the image of some curve $\gamma: I\to M$ such that $\gamma(t_0) = p$ and $\gamma'(t_0) = v$. Then $$\nabla_v Y = \nabla_v \widetilde Y.$$

**The Euclidean Connection:** In $T\Bbb R^n$, we define the *Euclidean connection* $\bar\nabla$ by formula $$\bar \nabla_XY= X(Y^1) \frac{\partial}{\partial x^1}+\dots + X(Y^n)\frac{\partial}{\partial x^n}.  $$
**The Tangential Connection on a Submanifold of $\Bbb R^n$:** Let $M\subseteq \Bbb R^n$ be an embedded submanifold. Define a connection $\nabla^\top$ on $TM$, called the *tangential connection*, by setting$$\nabla_X Y =\pi^\top(\bar \nabla_\widetilde X \widetilde Y|_M),$$where $\pi^\top: T\Bbb R^n \to TM$ is the tangential orthogonal projection onto $TM$, $\bar \nabla$ is the Euclidean connection on $\Bbb R^n$, and $\widetilde X$ and $\widetilde Y$ are smooth extensions of $X$ and $Y$ to an open set in $\Bbb R^n$. 

It is easy to compute covariant derivatives along curves in $M$ with respect to the tangential connection. Suppose $\gamma:I\to M$ is a smooth curve. Then $\gamma$ can be regarded as either a smooth curve in $M$ or a smooth curve in $\Bbb R^n$, and a smooth vector field $V$ along $\gamma$ that takes its values in $TM$ can be regarded as either a vector field along $\gamma$ in $M$ or a vector field along $\gamma$ along in $\Bbb R^n$. Let $\bar D_t$ denote the vcovariant derivative of $V$ along $\gamma$, as a curve in $\Bbb R^n$, with respect to the Euclidean connection $\bar \nabla$, and let $D_t^\top V$ denote its covariant derivative along $\gamma$, as a curve in $M$, with respect to the tangential connection. $\nabla^\top$. 

**Prop:** Let $M\subseteq\Bbb R^n$ be an embedded submanifold, $\gamma:I\to M$ a smooth curve in $M$, and $V$ a smooth vector field along $\gamma$ that takes its values in $TM$. Then for each $t\in I$, $$D_t^\top V(t) =\pi^\top(\bar D_t V(t)).  $$
These considerations can be extended to pseudo-Riemannian manifold as well. Let $(\Bbb R^{r,s}, \bar q^{(r, s)})$ be the pseudo-Euclidean space of signature $(r, s)$. If $M\subseteq \Bbb R^{r, s}$ is an embeded Riemannian or pseudo-Riemannian submanifold, then for each $p\in M$, the tangent space $T_p\Bbb R^{r,s}$ decomposes as a direct sum $T_p M\oplus N_p M$, where $N_p M = (T_p M)^\bot$ is the orthogonal complement of $T_p M$ with respect to $\bar q^{(r, s)}$. We let $\pi^\top: T_p R^{r, s} \to T_p M$ be the $\bar q^{(r, s)}$-orthogonal projection, and define the tangential connection $\nabla^\top$ on $M$ by $$\nabla_X Y := \pi^\top(\bar\nabla_{\widetilde X}\widetilde Y) $$where $\widetilde X$ and $\widetilde Y$ are smooth extensions of $X$ and $Y$ to a neighbourhood of $M$, and $\bar\nabla$ is the ordinary Euclidean connection on $\Bbb R^{r,s}$. 
# Geodesics

**Def:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM$. For every smooth curve $\gamma:I\to M$, we define the *accelaration of $\gamma$* to be the vector field $D_t\gamma'$ along $\gamma$. A smooth curve $\gamma$ is called a *geodesic*, with respect to the $\nabla$, if its acceleration is zero: $D_t\gamma' = 0$.

**Obs:** We see that in smooth local coordinates $(x^i)$, if we write the component functions of $\gamma$ as $\gamma(t) = (x^1(t),\dots, x^n(t))$, then it follows from the local representation of the covariant derivative on curves $$\ddot x^k(t) + \dot x^i (t) \dot x^j(t) \Gamma^k_{ij}(x(t)) = 0, $$where we use $x(t)$ as an abbreviation for the $n$-tuple of component functions $(x^1(t),\dots, x^n(t))$. This is a system of second-order ordinary differential equations for the real-valued fucntions $x^1,\dots, x^n$. 

**Existence and Uniqueness of Geodesics:** Let $M$ be a smooth manifold and $\nabla$ a connection in $TM$. For every $p\in M$, $w\in T_p M$, and $t_0\in\Bbb R$ there exists an open interval $I\subseteq \Bbb R$ containing $t_0$ and a geodesic $\gamma:I\to M$ satisfying $\gamma(t_0) = p$ and $\gamma'(t_0) = w$. Any two such geodesics agree on their common domain.

**Def:** A geodesic $\gamma:I\to M$ is said to be *maximal* if it cannot be extended to a geodesic on a larger interval, that is, if there does not exist a geodesic $\widetilde\gamma: \widetilde I\to M$ defined on an interval $\widetilde I$ defined on an interval $\widetilde I$ properly containing $I$ and satisfying $\widetilde\gamma|_I =\gamma$. A *geodesic segment* is a geodesic whose domain is a compact interval.

**Cor:** Let $M$ be a smooth manifold and let $\nabla$ be a connection in $TM$. For each $p\in M$ and $v\in T_p M$, there is a unique maximal geodesic $\gamma:I\to M$ with $\gamma(0) = p$ and $\gamma'(0) = v$, defined on some open interval $I$ containing $0$. 

**Example:** We see that the maximal geodesics on $\Bbb R^n$ with respect to the Euclidean connection are exactly the constant curves and straight lines with constant-speed parametrizations.

**Def:** The unique maximal geodesic $\gamma$ with $\gamma(0) = p$ and $\gamma'(0) = v$ is defined called simply *geodesics with initial point $p$ and initial velocity $v$*, and is denoted by $\gamma_v$. 

**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla^0$ and $\nabla^1$ be connections in $TM.$ $\nabla^0$ and $\nabla^1$ determine the same geodesics iff their difference tensor is antisymmetric, $D(X, Y) = -D(Y, X)$ for all $X$ and $Y$.

**Cor:** Let $M$ be a smooth manifold with or without boundary and let $\nabla^0$ and $\nabla^1$ be connections in $TM.$ $\nabla^0$ and $\nabla^1$ determine the same geodesics and have the same torsion tensor iff $\nabla^0$ and $\nabla^1$ are the same. 

**Cor:** Suppose $M\subseteq \Bbb R^n$ is an embedded submanifold. A smooth curve $\gamma:I \to M$ is a geodesic with respect to the tangential connection on $M$ iff its ordinary acceleration $\gamma''(t)$ is orthogonal to $T_{\gamma(t)} M$ for all $t\in I$.

**Prop:** Suppose $M$ is an embedded Riemannian or pseudo-Riemannian submanifold of the pseudo-Riemannian Euclidean space $\Bbb R^{r,s}$. A smooth curve $\gamma: I\to M$ is a geodesic with respect to $\nabla^\top$ iff $\gamma''(t)$ is $\bar q^{(r, s)}$-orthogonal to $T_{\gamma(t)}M$ for all $t\in I$. 

**Def:** A Riemannian or psuedo-Riemannian manifold $(M, g)$ is siad to be *geodesically complete* if every maximal geodesic is defined for all $t\in \Bbb R$, or equivalently if the domain of the [[The Exponential Map on Riemannian Manifolds|exponential map]] is all of $TM$. 

**Def:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM$. A *closed geodesic* in $M$ is a nonconstant geodesic segment $\gamma: [a, b]\to M$ such that ${\gamma(a) = \gamma(b)}$ and $\gamma'(a) = \gamma'(b)$. 

**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM.$ We see that a geodesic segment is closed iff it extends to a periodic geodesic on all of $\Bbb R$.

# Parallel Transport

**Def:** Let $M$ be a smooth manifold and let $\nabla$ be a connection in $TM$. A smooth vector or tensor field $V$ along a smooth curve $\gamma$ is said to be *parallel along* $\gamma$, with respect to th $\nabla$ if $D_t V = 0$. 

**Obs:** Thus a geodesic can be characterised as a curve whose velocity vector is parallel along the curve.

**Example:** Let $\gamma: I\to \Bbb R^n$ be a smooth curve, and let $V$ be a smooth vector field along $\gamma$. We see that $V$ is a parallel along $\gamma$ with respect to the Euclidean connection iff its component functions, with respect to the standard basis, are constants.

**Obs:** Given a smooth curve $\gamma$ with a local coordinate representation $\gamma(t) = (\gamma^1(t),\dots, \gamma^n(t))$, we see that a vector field $V$ is parallel along $\gamma$ iff $$\dot V^k (t) =- V^j(t)\dot\gamma^i(t) \Gamma^k_{ij}(\gamma(t)), \quad k = 1,\dots, n, $$with analogous expressions for tensor fields of other types. 

**Cor:** Suppose $M$ is a smooth manifold endowed with a connection $\gamma:I\to M$ is a smooth curve, and $Y\in {\frak X}(\gamma)$. We see that $Y$ is parallel along $\gamma$, then it is parallel along every reparametrization of $\gamma$.

**Th (Existestence and Uniqueness of Parallel Transport):** Suppose $M$ is a smooth manifold with or without boundary, and $\nabla$ is a connection in $TM$. Given a curve $\gamma:I\to M$, $t_0\in I$, a vector $v\in T_{\gamma(t_0)} M$ or tensor $v\in T^{(k, l)}(T_{\gamma(t)} M)$, there exists a unique parallel vector or tensor field $V$ along $\gamma$ such that $V(t_0) = v$.

**Def:** The vector or tensor field whose existence and uniqueness are proved in the above theorem is called the *parallel transport of $v$ along $\gamma$*. For each $t_0, t_1\in I$, we define a map $$P_{t_0, t_1}^\gamma: T_{\gamma(t_0)} M \to T_{\gamma(t_1)} M, $$called the *parallel transport map*, by setting $P_{t_0, t_1}^\gamma(v) := V(t_1)$ for each $T_{\gamma(t_0)} M$, where $V$ is the parallel transport of $v$ along $\gamma$. This map is linear, because the equation of parallelism is linear. Furthermore, it is an isomorphism because $P_{t_1, t_0}^\gamma$ is an inverse for it.

It is also useful to extend the parallel transport operation to curves that are merely piecewise smooth.

A smooth curve $\gamma:I \to M$ has a well-defined velocity $\gamma'(t)\in T_{\gamma(t)} M$ for each $t\in I$. We say that $\gamma$ is a *regular curve* if $\gamma'(t) \neq 0$ for $t\in I$. 

If $[a,b]\subseteq \Bbb R$ is a closed bounded interval, a *partition of $[a,b]$* is a finite sequence $(a_0, \dots, a_k)$ of real numbers such that $a = a_0 <a_1\dots <a_k = b$. Each interval $[a_{i-1}, a_i]$ is called a *subinterval of the partition*. If $M$ is a smooth manifold with or without boundary, a continuous curve segment $\gamma:[a,b]\to M$ is said to be *piecewise regular* if there exists a partition $(a_0, \dots, a_k)$ of $[a,b]$ such that $\gamma|_{[a_{i-1}, a_i]}$ is a regular curve segment for $i = 1,\dots k$. For brevity, we refer to a piecewise regular curve segment as an *admissible curve*, and any partition $(a_0, \dots, a_k)$ such that $\gamma|_{[a_{i-1}, a_i]}$ is smooth for each $i$ an *admissible partition of $\gamma$*. We also consider any map $\gamma:\set{a}\to M$ to be an admissible curve.

**Def:** Given an admissible curve $\gamma:[a,b]\to M$, a map $V: [a,b]\to TM$ such that $V(t)\in T_{\gamma(t)}$ for each $t$ is called a *piecewise smooth vector fiedl along $\gamma$* if $V$ is continuous and there is an admissible partition $(a_0, \dots, a_k)$ for $\gamma$ such that $V$ is smooth on each subinterval $[a_{i-1}, a_i]$. We will call any such partition an *admissible partition for $V$.* A piecewise smooth vector field $V$ along $\gamma$ is said to be *parallel along $\gamma$* if $D_tV = 0$ wherever $V$ is smooth.

**Th:** Suppose $M$ is a smooth manifold with or without boundary, and $\nabla$ is a connection in $TM$. Given an admissible curve $\gamma:I\to M$, $t_0\in I$, a vector $v\in T_{\gamma(t_0)} M$ or tensor $v\in T^{(k, l)}(T_{\gamma(t)} M),$ there exists a unique piecewise smooth parallel vector or tensor field $V$ along $\gamma$ such that $V(t_0) = v$, and $V$ is smooth wherever $\gamma$ is. 

This result needs theorems in the [[existence of solutions of first order differential equations]]. 

**Def:** Given any basis $(b_1, \dots, b_n)$ for $T_{\gamma(t_0)} M$, we can parallel transport vectors $b_i$ along $\gamma$, thus obtaining an $n$-tuple of parallel vector fields $(E_1, \dots, E_n)$ along $\gamma$. Because each parallel transport map is an isomorphism, the vectors $(E_i(t))$ form a basis for $T_{\gamma(t)} M$ at each $\gamma(t)$. Such an $n$-tuple of vector fields along $\gamma$ is called a *parallel frame along* $\gamma$. Every smooth, or piecewise smooth, vector field along $\gamma$ can be expressed in terms of such a frame as $V(t) = V^iE_i(t)$, and then the properties of covariant derivatives along curves, together with the fact that the $E_i$'s are parallel imply  $$D_tV(t) = \dot V^i (t) E_i(t)$$wherever $V$ and $\gamma$ are smooth. This means that a vector field is parallel along $\gamma$ iff its component functions with respect to the frame $(E_i)$ are constants.

**Obs:** The parallel transport map is the means by which a connection 'connects' nearby tangent spaces.

**Th (Parallel Transport Determines Covariant Differentiation):** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection in $TM$. Suppose $\gamma: I \to M$ is a smooth curve and $V$ is a smooth vector field along $\gamma$. For each $t_0\in I$, $$D_t V (t_0) = \lim_{t_1\to t_0} \frac{P_{t_1 t_0}^\gamma V(t_1)- V(t_0)}{t_1-t_0}. $$
**Cor (Parallel Transport Determines the Connection):** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection in $TM$. Suppose $X$ and $Y$ are smooth vector fields on $M$. For every $p\in M$, $$\nabla_XY|_p = \lim_{h\to 0} \frac{P_{h, 0}^\gamma Y_{\gamma(h)} - Y_p}{h}, $$where $\gamma:I \to M$ is any smooth curve such that $\gamma(0) = p$ and $\gamma'(0) = X_p.$

**Def:** A smooth vector or tensor field is said to be *parallel*, with respect to $\nabla$ if it is parallel along every smooth curve in $M$. 

**Obs:** We see that a parallel tensor field on a smooth manifold is the natural generalization of constant tensor fields on $\Bbb R^n$. 

**Prop:** Suppose $M$ is a smooth manifold with or without boundary, $\nabla$ is a connection in $TM$, and $A$ is a smooth vector or tensor field on $M$. Then $A$ is parallel on $M$ iff $\nabla A = 0$

**Th:** Suppose $G$ is a Lie group. There is a unique connection $\nabla$ in $TG$ with the property that every left-invariant vector field is parallel. We call this connection the *Cartan-Schouten connection* or the canonical left invaraint connection. Additionally, the torsion tensor of $\nabla$ is $\tau(X, Y) = -[X,Y]$. Lastly, we see that $\nabla$ is symmetric iff $G$ is abelian. 

# Pullback Connections

**Lemma:** Suppose $M$ and $\widetilde M$ are smooth manifolds with or without boundary. If $\widetilde \nabla$ is a connection in $T\widetilde M$ and $\varphi: M\to \widetilde M$ is a diffeomorphism, then the map $\varphi^*\widetilde\nabla: {\frak X}(M) \times {\frak X}(M) \to {\frak X}(M)$ defined by $$(\varphi^*\widetilde \nabla )_X Y := (\varphi^{-1})_* \left(\widetilde \nabla_{\varphi_* X}(\varphi_* Y)\right) $$is a connection in $TM$, called the *pullback of $\widetilde\nabla$ by $\varphi$.*

**Prop (Properties of Pullback Connections):** Suppose $M$ and $\widetilde M$ are smooth manifolds with or without boundary, and $\varphi: M\to \widetilde M$ is a diffeomorphism. Let $\widetilde \nabla$ be a connection in $T\widetilde M$ and let $\nabla := \varphi^*\widetilde\nabla$ be the pullback connection in $TM$. Suppose $\gamma:I \to M$ is a smooth curve.
- $\varphi$ takes covariant derivatives along curves to covariant derivatives along curves: if $V$ is a smooth vector field along $\gamma$, then $$d\varphi \circ D_t V = \widetilde D_t (d\varphi\circ V), $$where $D_t$ is covariant differentiation along $\gamma$ with respect to $\nabla$, and $\widetilde D_t$ is a covariant differenitation along $\varphi \circ \gamma$ with respect to $\widetilde \nabla$.
- $\varphi$ takes geodesics to geodesics: if $\gamma$ is a $\nabla$-geodesic in $M$, then $\varphi\circ \gamma$ is a $\widetilde\nabla$-geodesic in $\widetilde M$.
- $\varphi$ takes parallel transport to parallel transport: for every $t_0, t_1\in I$, $$d\varphi_{\gamma(t_1)} \circ P_{t_0, t_1}^\gamma = P_{t_0, t_1}^{\varphi\circ \gamma} \circ d\varphi_{\gamma(t_0)}. $$