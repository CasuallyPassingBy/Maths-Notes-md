---
tags:
  - DifferentialGeometry
---
Subjects: [[Differential Geometry]]
Links: [[Koszul Connections on Smooth Manifolds]], [[The Normal Bundle of a Riemannian Submanifold]], [[The Tangent Bundle of a Smooth Manifold]], [[Tangent-Cotangent Tensor Bundles of a Smooth Manifold]], [[Tangent-Cotangent Tensor Bundles of a Smooth Manifold]], [[Vector Fields on Smooth Manifolds]]

**Def:** Suppose $M$ is a smooth manifold with or without boundary. A connection in the tangent bundle is often called simply a *connection on $M$*, or an *affine connection* on $M$. 

Suppose $M$ is a smooth manifold with or without boundary. By the definition we just gave, a connection in $TM$ is a map$$\nabla: {\frak X}(M) \times {\frak X}(M) \to {\frak X}(M)$$resembles the characterisation of $(1, 2)$-tensor fields given by the tensor characterization lemma, a connection in $TM$ is not a tensor field because it is not linear over $\mathcal C^\infty(M)$ in its second argument, but instead satisfies the product rule.



**Def:** For computations, we need to examine how a connection appears in terms of a local frame. Let $(E_i)$ be a smoot local frame for $TM$ on an open subset $U\subseteq M$. For evevery choice of indices $i$ and $j$, we can expand the vector fields $\nabla_{E_i} E_j$ in terms of this same frame: $$\nabla_{E_i} E_j = \Gamma^k_{ij} E_k.$$As $i, j$ and $k$ range from $1$ to $n=\dim M$, this defines $n^3$ smooth functions $\Gamma^{k}_{ij}: U \to\Bbb R$, called the *connection coefficients of $\nabla$* with respect to the given frame.  

**Prop:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be the connection in $TM$. Suppose $(E_i)$ is a smooth local frame over an open subset $U\subseteq M$, and let $\{\Gamma^k_{ij}\}$ be the coefficients of $\nabla$ with respect to this frame. For smooth vector fields $X, Y\in \mathfrak X(U)$, written in terms of the frame as $X = X^i E_i$, $Y= Y^i E_i$, one has$$\nabla_X Y = (X(Y^k) + X^i Y^j \Gamma^k_{ij}) E_k $$
**Prop (Transformation Law for Connection Coefficients):** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection in $TM$. Suppose we are given two smooth local frames $(E_i)$ and $(\widetilde E_i)$ for $TM$ on an open subset $U\subseteq M$, related by $\widetilde E_i = A^j_i E_j$ for some matrix of functions $(A_i^j)$. Let $\Gamma^k_{ij}$ and $\widetilde \Gamma^k_{ij}$ denote the connection coefficients of $\nabla$ with respect to these two frames. Then $$\widetilde \Gamma^k_{ij} = (A^{-1})^k_p A ^q_ i A^r_j \Gamma^p_{qr} + (A^{-1})^k_p A^q_i E_q(A^p_j).$$
**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM,$ and let $p\in M$ and $v\in T_p M$. Suppose $Y$ and $\widetilde Y$ are two smooth vector fields that agree at points in the image of some curve $\gamma: I\to M$ such that $\gamma(t_0) = p$ and $\gamma'(t_0) = v$. Then $$\nabla_v Y = \nabla_v \widetilde Y.$$

## Existence of Affine Connections

**Example:** 
- **The Euclidean Connection:** In $T\Bbb R^n$, we define the *Euclidean connection* $\bar\nabla$ by formula $$\bar \nabla_XY= X(Y^1) \frac{\partial}{\partial x^1}+\dots + X(Y^n)\frac{\partial}{\partial x^n}.  $$
- **The Tangential Connection on a Submanifold of $\Bbb R^n$:** Let $M\subseteq \Bbb R^n$ be an embedded submanifold. Define a connection $\nabla^\top$ on $TM$, called the *tangential connection*, by setting$$\nabla_X Y =\pi^\top(\bar \nabla_\widetilde X \widetilde Y|_M),$$where $\pi^\top: T\Bbb R^n \to TM$ is the tangential orthogonal projection onto $TM$, $\bar \nabla$ is the Euclidean connection on $\Bbb R^n$, and $\widetilde X$ and $\widetilde Y$ are smooth extensions of $X$ and $Y$ to an open set in $\Bbb R^n$. 

**Lemma:** Suppose $M$ is a smooth $n$-manifold with or without boundary, and $M$ admits a global frame $(E_i)$. Formula $$\nabla_X Y = (X(Y^k) + X^i Y^j \Gamma^k_{ij}) E_k $$ gives a one-to-one correspondence between connections in $TM$ and choices of $n^3$ smooth real-valued functions $\{\Gamma^k_{ij}\}$ on $M$. 

**Prop:** The tangent bundle of every smooth manifold with or without boundary admits a connection. 

**Prop (The Difference Tensor):** Let $M$ be a smooth manifold with or without boundary. For any two connections $\nabla^0$ and $\nabla^1$ in $TM$, define a map $D: \mathfrak X(M) \times\mathfrak X(M)\to \mathfrak X(M)$ by $$D(X, Y) := \nabla^1_XY- \nabla_X^0 Y. $$Then $D$ is bilinear over $\mathcal C^\infty(M)$, and thus defines a $(1, 2)$-tensor field called the *difference tensor between $\nabla^0$ and $\nabla^1$.*

**Th:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla^0$ be any connection in $TM$. Then the set $\mathcal A(TM)$ of all affine connections in $TM$ is equal to the following affine space:$$\mathcal A(TM) = \{\nabla^0 + D\mid D\in \Gamma(T^{(1,2)}TM)\}, $$where $D\in \Gamma(T^{(1,2)}TM)$ is interpreted as a map from $\mathfrak X(M)\times\mathfrak X(M)$ to $\mathfrak X(M)$, and $\nabla^0+D: \mathfrak X(M)\times\mathfrak X(M)\to\mathfrak X(M)$ is defined by $$(\nabla^0+ D)_X(Y) := \nabla^0_X Y + D(X, Y). $$
**Def:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM$. We define a map $\tau: {\frak X}(M) \times {\frak X}(M) \to {\frak X}(M)$ by $$\tau(X, Y) = \nabla_X Y- \nabla_YX -[X,Y]. $$This map is called the *torsion tensor of $\nabla$*

**Prop:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection on $TM$, and $\tau$ be the torsion tensor of $\nabla$. We see that $\tau$ is a $(1, 2)$-tensor field. We can also interpret $\tau$ to be a $TM$ valued differential $2$-form, $\tau\in \Omega^2(M, TM)$. 

**Def:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM$. We say that $\nabla$ is *symmetric* if its torsion vanishes.

**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM.$The connection $\nabla$ is symmetric iff for every local frame, the connection coefficients satisfy: $$\Gamma^k_{ij} - \Gamma^k_{ji} = c^k_{ij}$$
where $[E_i, E_j] = c^k_{ij} E_k$. In particular, the connection $\nabla$ is symmetric iff for every coordinate frame, the connection coefficients are symmetric $\Gamma^k_{ij} = \Gamma^k_{ji}$. 

**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla^0$ and $\nabla^1$ be connections in $TM.$ $\nabla^0$ and $\nabla^1$ have the same torsion iff their difference tensor is symmetric, $D(X, Y) = D(Y, X)$ for all $X$ and $Y$. 

**Prop:** Let $M$ be a smooth $n$-manifold and $\nabla$ a connection in $TM$, let $(E_i)$ be a local frame on some open subset $U\subseteq M$, and let $(\varepsilon^i)$ be the dual coframe.
- There is a uniquely determine $n\times n$ matrix of smooth $1$-forms $({\omega_i}^j)$ on $U$, called the *connection $1$-forms* for this frame, such that **$$\nabla_X E_i = {\omega_i}^j (X) E_j $$for all $X\in {\frak X}(U)$.
- *Cartan's first structure equation:* These forms satisfy the following equation, due to Élie Cartan: $$d\varepsilon^j = \varepsilon^i\wedge {\omega_i}^j + \tau^j, $$where $\tau^1,\dots, \tau^n\in \Omega^2(M)$ are the *torsion $2$-forms*, defined in terms of the torsion tensor $\tau$ and the frame $(E_i)$ by $$\tau(X, Y) = \tau^j(X, Y)E_j. $$
**Prop:** If $M$ is an embeded Riemannian or pseudo-Riemannian submanifold of a Euclidean or psuedo-Euclidean space, then the tangential connection on $M$ is symmetric. 

# Covariant Derivaties of Tensor Bundles

**Prop:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection in $TM.$ Then $\nabla$ uniquely determines a connection in each tensor bundle $T^{(k, l)}TM$, also denoted by $\nabla$, such that the following four conditions are satisfied.
- In $T^{(1, 0)}TM= TM$, $\nabla$ agrees with the given connection.
- $T^{(0,0)}TM = M\times R$, $\nabla$ is given by ordinary differntiation of fucntions $$\nabla_X f = Xf. $$
- $\nabla$ obeys the following product rul with respect to the tensor products:$$\nabla_X (F\otimes G) = (\nabla_XF)\otimes G + F\otimes (\nabla_XG).$$
- $\nabla$ commutes with all contractions: if $\text{``tr''}$ denotes a trace on any pair of indices, one covariant and one contravariant, then$$\nabla_X (\text{tr } F) = \text{tr }(\nabla_X F).$$
This connection also satisfies the following additional properties:
- $\nabla$ obeys the following product rule with respect to the natural pairing between a covector field $\omega$ and a vector field $Y$: $$\nabla_X\langle \omega, Y\rangle = \langle \nabla_X\omega, Y\rangle + \langle \omega, \nabla_X Y\rangle. $$
- For all $F\in \Gamma(T^{(k, l)} TM)$, smooth $1$-form $\omega^1,\dots, \omega^k$, and smooth vector fields $Y_1,\dots, Y_l$, $$
\begin{align*}
(\nabla_X F)(\omega^1,\dots, \omega^k, Y_1,\dots, Y_l) &= X(F(\omega^1,\dots, \omega^k, Y_1,\dots, Y_l)) \\& - \sum_{i = 1}^k F(\omega^1,\dots,\nabla_X\omega^i,\dots \omega^k, Y_1,\dots, Y_l) \\
& - \sum_{j = 1}^l F(\omega^1,\dots, \omega^k, Y_1,\dots,\nabla_X Y_j ,\dots, Y_l).
\end{align*} $$
**Prop:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection in $TM.$ Suppose $(E_i)$ is a local frame for $M$, $(\varepsilon^j)$ is its dual coframe, and $\{\Gamma_{ij}^k\}$ are the connections coefficients of $\nabla$ with respect to this frame. Let $X$ be a smooth vector field, and let $X^iE_i$ be its local expression in terms of this frame.
- The covariant derivative of a $1$-form $\omega = \omega_i \varepsilon^i$ is given locally by $$\nabla_X (\omega) =(X(\omega_k)- X^j\omega_i\Gamma^i_{jk})\varepsilon^k. $$
- If $F\in \Gamma(T^{(k, l)} TM)$ is a smooth mixed tensor field of any rank, expressed locally as, $$F = F^{i_1,\dots, i_k}_{j_1,\dots, j_l} E_{i_1}\otimes \dots\otimes E_{i_k}\otimes \varepsilon^{j_1}\otimes \dots\otimes \varepsilon^{j_l}, $$then the covariant derivative of $F$ is given locally by $$\nabla_X F = \left(X\left(F^{i_1,\dots, i_k}_{j_1,\dots, j_l}\right)+ \sum_{s = 1}^k X^m F^{i_1,\dots,p,\dots i_k}_{j_1,\dots, j_l}\Gamma^{i_s}_{mp}-\sum_{s = 1}^lX^m F^{i_1,\dots, i_k}_{j_1,\dots, p,\dots  j_l}\Gamma^p_{mj_s}\right)E_{i_1}\otimes \dots\otimes E_{i_k}\otimes \varepsilon^{j_1}\otimes \dots\otimes \varepsilon^{j_l}.$$
**Prop (The Total Covariant Derivative):** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM$. For every $F\in \Gamma(T^{(k, l)}TM)$, the map $$\nabla F: (\Omega^1(M))^k \times (\mathfrak X(M))^l \times \mathfrak X(M) \to \mathcal C^\infty(M) $$given by $$(\nabla F)(\omega^1,\dots, \omega^k, Y_1,\dots, Y_l, X)= (\nabla_X F)(\omega^1,\dots, \omega^k, Y_1,\dots, Y_l) $$defines a smooth $(k, l+1)$-tensor field on $M$ called the *total covariant derivative of $F$.*

**Note:** This perspective allows us to rephrase the definition of a connection entirely in terms of bundle-valued 1-forms. Let $\nabla: \Gamma(TM) \to \Gamma(T^*M \otimes TM)= \Gamma(\text{Hom}(TM))$ be an $\Bbb R$-linear map that satisfies the product rule of this form $$\nabla(fY) = df\otimes Y+ f\nabla Y$$for any $f \in C^\infty(M)$ and $Y \in \Gamma(TM)$. We then recover Lee's directional derivative via ${\nabla_X Y := (\nabla Y)(X)}$.

**Note:** When we write the components of a total covariant derivative in terms of a local frame, it is standard practice to use a semicolon to separate indices resulting from differentiation from the preceeding indices. Thus, for example, if $Y$ is a vector field written in coordinates as $Y = Y^iE_i$, the components of the $(1, 1)$-tensor field $\nabla Y$ are written as ${Y^i}_{; j}$, so that $$\nabla Y = {Y^i}_{;j} E_i \otimes \varepsilon^j, \qquad \text{with} \qquad {Y^i}_{;j}= E_j Y^i + Y^k \Gamma^i_{jk}. $$For a $1$-form $\omega$, the formula reads $$\nabla \omega = \omega_{i;j} \varepsilon^i\otimes \varepsilon^j, \qquad \text{with} \qquad \omega_{i;j} = E_j\omega_i - \omega_k \Gamma^k_{ij}.$$
**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM;$ and let $(E_i)$ be a smooth local frame for $TM$ and $\{\Gamma_{ij}^k\}$ the corresponding connection coeficients. The components of the toal covariant derivative of a $(k, l)$-tensor field $F$ with respect to this given frame are given by $$F^{i_1,\dots, i_k}_{j_1,\dots,j_l; m}  = E_m\left(F^{i_1,\dots, i_k}_{j_1,\dots, j_l}\right) + \sum_{s= 1}^k F^{i_1,\dots, p,\dots, i_k}_{j_1,\dots,   j_l }\Gamma^{i_s}_{mp} - \sum_{s = 1}^lF^{i_1,\dots, i_k}_{j_1,\dots, p, \dots, j_l} \Gamma^p_{m{j_s}}.$$
**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM;$ and let $(E_i)$ be a smooth local frame for $TM$ and $\{\Gamma_{ij}^k\}$ the corresponding connection coeficients. Suppose $F$ is a smooth $(k, l)$-tensor field and $G$ is a smooth $(r, s)$-tensor field. Then the comonents of the total covariant derivative of $F\otimes G$ are given by $$(\nabla (F \otimes G))^{i_1,\dots, i_k, p_1, \dots, p_r}_{j_1,\dots,j_l,q_1,\dots,q_s; m} = F^{i_1,\dots, i_k}_{j_1,\dots,j_l; m} G^{p_1,\dots, p_r}_{q_1,\dots,q_s} + F^{i_1,\dots, i_k}_{j_1,\dots,j_l}G^{p_1,\dots, p_r}_{q_1,\dots,q_s; m}.$$This formula can be written to be more suggestive of the product rule for ordinary derivatives: $$ \left(F^{i_1,\dots, i_k}_{j_1,\dots,j_l} G^{p_1,\dots, p_r}_{q_1,\dots,q_s}\right)_{;m} = F^{i_1,\dots, i_k}_{j_1,\dots,j_l; m} G^{p_1,\dots, p_r}_{q_1,\dots,q_s} + F^{i_1,\dots, i_k}_{j_1,\dots,j_l}G^{p_1,\dots, p_r}_{q_1,\dots,q_s; m}.$$
## Second Covariant Derivatives

Having defined the tensor field $\nabla F$ for a $(k, l)$-tensor field $F$, we can in turn take its total covariant derivative and obtain a $(k, l+2)$-tensor field $\nabla^2 F := \nabla(\nabla F)$. 

**Def:** Given vector fields $X, Y\in {\frak X}(M)$, let us introduce the notation $\nabla^2_{X, Y} F$ for the $(k, l)$-tensor field obtained by inserting $X, Y$ in the last two slots of $\nabla^2F$: $$\nabla_{X,Y}^2F(\dots) = \nabla^2 F(\dots, Y, X).$$
**Prop:** Let $M$ be a smooth manifold with or without boundary and let $\nabla$ be a connection in $TM.$For every smooth vector field or tensor field $F$, $$\nabla^2_{X, Y} F = \nabla_X(\nabla _Y F) - \nabla_{(\nabla_X Y)} F. $$
**The Covariant Hessian:** Let $u$ be a smooth function on $M$. The  $\nabla u \in \Omega^1(M)$ is just the $1$-form $du$. The $2$-tensor $\nabla^2u = \nabla (du)$ is called the *covariant Hessian of $u$.* We see that if $X, Y\in {\frak X}(M)$, then $$\nabla^2 u(X, Y) = \nabla^2_{X, Y} u = \nabla_X(\nabla_Y u) - \nabla_{(\nabla_X Y)} u = Y(Xu) - (\nabla_Y X) u .$$In any local coordinates, it is $$\nabla^2 u= u_{;ij} dx^i \otimes dx^j, \qquad \text{with} \qquad u_{;ij} = \partial_j\partial_i u - \Gamma^k_{ji} \partial_k u.$$
**Prop:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla$ be a connection in $TM.$ We see that $\nabla$ is symmetric iff the covariant Hessian $\nabla^2 u$ of every smooth function ${u\in\mathcal C^\infty(M)}$ is a symmetric $2$-tensor field.

**Cor:** The Euclidean connection $\bar\nabla$ on $\Bbb R^n$ is symmetric.