---
tags:
  - DifferentialGeometry
aliases:
---
 Subjects: [[Differential Geometry]]
Links: [[Vector Bundles on Smooth Manifolds]], [[The Tangent Bundle of a Smooth Manifold]], [[Local and Global Sections of Vector Bundles]]

**Def:** $\pi: E\to M$ be a smooth vector bundle over a smooth manifold $M$ with or without boundary, and let $\Gamma(E)$ denote the space of smooth sections $E$. A *connection in $E$* is a map $$\nabla: {\frak X}(M) \times \Gamma(E) \to \Gamma(E), $$written $(X, Y)\mapsto \nabla_XY$, satisfying the following properties:
- $\nabla_X Y$ is linear over $\mathcal C^\infty (M)$ in $X$; for $f_1, f_2\in \mathcal C^\infty(M)$ and $X_1, X_2\in {\frak X}(M)$, $$\nabla_{f_1 X_1+ f_2 X_2} Y = f_1\nabla_{X_1} Y + f_2\nabla_{X_2} Y.$$
- $\nabla_X Y$ is linear over $\Bbb R$ in $Y$; for all $a_1, a_2\in \Bbb R$ and $Y_1, Y_2\in \Gamma(E)$, $$\nabla_X(a_1 Y_1+ a_2Y_2) = a_1\nabla_X Y_1 + a_2\nabla_X Y_2. $$
- $\nabla$ satisfies the following product rule: for $f\in\mathcal C^\infty(M)$, $$\nabla_X(fY) = f\nabla_X Y+ (Xf) Y.$$
$\nabla_X Y$ is called the *covariant derivative of $Y$ in the direction of $X$.* This is a variety of types of connections that are useful in different circumstances. The type of connections we have defined here is sometimes called a *Koszul connection* to distinguish it from other types. 

**Lemma (Locality):** Suppose $\nabla$ is a connection in a smooth vector bundle $E\to M$. For every $X\in \mathfrak X(M)$, $Y\in \Gamma(E)$, and $p\in M$, the covariant derivative $\nabla_X Y|_p$ depends only on the values of $X$ and $Y$ in an arbitrarily small neighbourhood of $p$. More precisely, if $X = \widetilde X$ and $Y = \widetilde Y$ on a neighbourhood of $p$, then $\nabla_X Y|_p = \nabla_{\widetilde X}\widetilde Y|_p$. 

**Prop (Restriction of a Connection):** Suppose $\nabla$ is a connection in a smooth vector bundle $E\to M$. For every open subset $U\subseteq M$, there is a unique connection $\nabla^U$ on the restricted $E|_U$ that satisfies the following relation for every $X\in \mathfrak X(M)$ and $Y\in \Gamma(E)$: $$\nabla^U_{(X|_U)}(Y|_U) = (\nabla_X Y)|_U. $$

So this means that we can refer to the restricted connection as $\nabla$ instead of $\nabla^U$, because the proposition guarantees no ambiguity in doing so.

**Prop:**  Suppose $\nabla$ is a connection in a smooth vector bundle $E\to M$. For every $X\in \mathfrak X(M)$, $Y\in \Gamma(E)$, and $p\in M$, the covariant derivative $\nabla_X Y|_p$ depends only the values of $Y$ in an arbitrarily small neighbourhood of $p$ and the value of $X$ at $p$. More precisely, if $X|_p = \widetilde X|_p$ and $Y = \widetilde Y$ on a neighbourhood of $p$, then $\nabla_X Y|_p = \nabla_{\widetilde X}\widetilde Y|_p$. 

**Prop (The Total Covariant Derivative):** Let $M$ be a smooth manifold with or without boundary, let $E\to M$ be a smooth vector bundle, and let $\nabla$ be a connection in $E$. For every $F\in \Gamma(E)$, the map $$\nabla F: \Gamma(E^*) \times \mathfrak X(M) \to \mathcal C^\infty(M) $$given by $$(\nabla F)(\omega, X) = \langle\omega, \nabla_X F\rangle $$defines a smooth section of $\nabla F\in \Gamma(T^*M \otimes E)$ called the *total covariant derivative of $F$.*

**Note:** This perspective allows us to rephrase the definition of a connection entirely in terms of bundle-valued 1-forms. Let $\nabla: \Gamma(E) \to \Gamma(T^*M \otimes E)= \Gamma(\text{Hom}(TM, E))$ be an $\Bbb R$-linear map that satisfies the product rule of this form $$\nabla(fY) = df\otimes Y+ f\nabla Y$$for any $f \in C^\infty(M)$ and $Y \in \Gamma(E)$. We then recover Lee's directional derivative via ${\nabla_X Y := (\nabla Y)(X)}$. Lastly, we can think of a connection $\nabla$ to be a linear map ${\nabla:\Omega^0(M, E) \to \Omega^1(M, E)}$, using our notation for $E$[[Vector-valued Differential Forms|-valued forms]].

**Prop (The Difference Tensor):** Let $M$ be a smooth manifold with or without boundary, and $E\to M$ be a smooth vector bundle over $M$. For any two connections $\nabla^0$ and $\nabla^1$ in $E$, define a map by $$D(X, Y) := \nabla^1_XY- \nabla_X^0 Y. $$Then $D$ is bilinear over $\mathcal C^\infty(M)$, and thus defines a $(1, 2)$-tensor field called the *difference tensor between $\nabla^0$ and $\nabla^1$.*

**Th:** Let $M$ be a smooth manifold with or without boundary, and let $\nabla^0$ be any connection in $E$. Then the set $\mathcal A(E)$ of all affine connections in $E$ is equal to the following affine space:$$\mathcal A(TM) = \{\nabla^0 + D\mid D\in \Gamma(T^*M \otimes E^* \otimes E)\}, $$where $D\in \Gamma(T^*M \otimes E^* \otimes E)$ is interpreted as a map from $\Gamma(TM)\times\Gamma(E)$ to $\Gamma(E)$, and $\nabla^0+D: \mathfrak X(M)\times\Gamma(E)\to\Gamma(E)$ is defined by $$(\nabla^0+ D)_X(Y) := \nabla^0_X Y + D(X, Y). $$

# Induced Connections

**Prop:** Let $M$ be a smooth manifold, and $E\to M$ be a smooth vector bundle over $M$.  If $\nabla$ is a connection on $E$, then there's an induced connection $\nabla^*$ on $E^*$ defined implicitly $$d(\langle\omega, Y\rangle)(X)=\nabla_X\langle \omega, Y\rangle  = \langle \nabla^*_X\omega, Y\rangle + \langle \omega, \nabla_XY\rangle, $$
where $X\in \Gamma(TM)$, $Y\in \Gamma(E)$ and $\omega\in \Gamma(E^*)$, and $\langle \cdot,\cdot \rangle$ the natural pairing between a vector space and its dual. 

**Prop:** Let $E\to M$ and $F\to M$ be smooth vector bundles. If $\nabla^E$ and $\nabla^F$ are connections on $E$ and $F$, respectively, then the *direct sum connection* on $E\oplus F$  by the formula $$(\nabla^E\oplus \nabla^F)_X(s\oplus t) = \nabla_X^E(s) \oplus t + s\oplus \nabla_X^F(t), $$where $s\in \Gamma(E)$, $t\in \Gamma(F)$, $X\in {\frak X}(M)$. 

**Prop:** Let $E\to M$ and $F\to M$ be smooth vector bundles. If $\nabla^E$ and $\nabla^F$ are connections on $E$ and $F$, respectively, then the *tensor product connection* on $E\otimes F$  by the formula $$(\nabla^E\otimes \nabla^F)_X(s\otimes t) = \nabla_X^E(s) \otimes t + s\otimes \nabla_X^F(t), $$where $s\in \Gamma(E)$, $t\in \Gamma(F)$, $X\in \Gamma(TM)$. 

By repeated application of the above construction applied to the tensor product ${E^{\otimes (k+1)} = (E^{\otimes k})\otimes E}$, one also obtaines the tensor power connection on $E^{\otimes k}$ for any $k\ge 1$ and vector bundle $E$. 

**Cor:** Since the symmetric power and exterior power of a vector bundle may be viewed naturally as subspaces of the tensor power, $S^k E, \bigwedge^{\!k}E \subseteq E^{\otimes k}$, the definition of the tensor product connection applies in a straightforward manner to this setting. Explicitly, we define the *symmetric product connection* by $$\nabla_X^{\odot2}(s\odot t) = \nabla_X s \odot t + s\odot \nabla_Xt $$and the *exterior product connection* by  $$\nabla_X^{\wedge 2}(s\wedge t) = \nabla_X s \wedge t + s \wedge \nabla_Xt $$
for all $s, t\in\Gamma(E)$, $X\in \Gamma (TM)$.

**Obs:** Repeated applications of these products gives induced *symmetric power* and *exterior power connection* on $S^k E$ and $\bigwedge^{\!k}E$ 

**Prop:** Let $M$ be a smooth manifold with or without boundary, let $E\to M$ be a smooth vector bundle, and let $\nabla$ be a connection in $E$. Then $\nabla$ uniquely determines a connection in each tensor bundle $T^{(k, l)}E$, also denoted by $\nabla$, such that the following four conditions are satisfied.
- In $T^{(1, 0)}E= E$, $\nabla$ agrees with the given connection.
- $T^{(0,0)}E = M\times R$, $\nabla$ is given by ordinary differentiation of functions $$\nabla_X f = Xf. $$
- $\nabla$ obeys the following product rule with respect to the tensor products:$$\nabla_X (F\otimes G) = (\nabla_XF)\otimes G + F\otimes (\nabla_XG).$$
- $\nabla$ commutes with all contractions: if $\text{``tr''}$ denotes a trace on any pair of indices, one covariant and one contravariant, then$$\nabla_X (\text{tr } F) = \text{tr }(\nabla_X F).$$
This connection also satisfies the following additional properties:
- $\nabla$ obeys the following product rule with respect to the natural pairing between a $\omega\in\Gamma(E^*)$ and a smooth section $Y\in\Gamma(E)$: $$\nabla_X\langle \omega, Y\rangle = \langle \nabla_X\omega, Y\rangle + \langle \omega, \nabla_X Y\rangle. $$
- For all $F\in \Gamma(T^{(k, l)} E)$, smooth sections $\omega^1,\dots, \omega^k\in \Gamma(E^*)$, and smooth sections $Y_1,\dots, Y_l\in \Gamma(E)$, $$
\begin{align*}
(\nabla_X F)(\omega^1,\dots, \omega^k, Y_1,\dots, Y_l) &= X(F(\omega^1,\dots, \omega^k, Y_1,\dots, Y_l)) \\& - \sum_{i = 1}^k F(\omega^1,\dots,\nabla_X\omega^i,\dots \omega^k, Y_1,\dots, Y_l) \\
& - \sum_{j = 1}^l F(\omega^1,\dots, \omega^k, Y_1,\dots,\nabla_X Y_j ,\dots, Y_l).
\end{align*} $$