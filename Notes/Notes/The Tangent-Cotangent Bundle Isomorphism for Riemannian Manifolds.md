---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]], [[Differential Geometry]]
Links: [[Riemannian Metrics on Smooth Manifolds]], [[Correlations, Musical Isomorphisms]], [[Dual Vector Spaces]], [[Vector Bundles on Smooth Manifolds]], [[Bundle Homomorphisms for Vector Bundles]], [[Tensor Product of Linear Functions]]

An inner product determines a canonical isomorphism between a vector space and its dual, by [[Orthogonal Bases#Riesz Representation Theorem|Riesz' Representation Theorem]]. Given a Riemannian metric $g$ on a manifold $M$, we define $\widehat g: TM \to T^*M$ as follows. For each $p\in M$ and each $X_p\in T_pM$, we let $$\widehat g(X_p)(Y_p) := g_p(X_p, Y_p)$$for all $Y_p\in T_pM$. 

Since $\widehat g(X)(Y)$ is linear over $\mathcal C^\infty(M)$ as a function of $Y$, we know that $\widehat g(X)$ is a smooth covector field; and because $\widehat g(X)$ is linear $\mathcal C^\infty(M)$ as a function of $X$, this define $\widehat g$ as a smooth bundle map. We are going to use the same symbol to refer to the bundle map $\widehat g:TM \to T^*M$ and the linear map on section $\widehat g: \mathfrak X(M) \to \mathfrak X^*(M)$. 

We see that $\widehat g$ is injective at each point, because $\widehat g(X_p) = 0$, implies that $\widehat g(X_p)(X_p) = \langle X_p,X_p\rangle_p$, which implies that $X_p = 0$. Thus we see that $\widehat g$ is bijective, so it is a bundle isomorphism.

Given a smooth local frame $(E_i)$ and its dual coframe $(\varepsilon^i)$, let $g = g_{ij}\varepsilon^i\varepsilon^j$ be the local expression for $g$. If $X = X^iE_j$ is a smooth vector field, the covector field $\hat g(X)$ has the coordinate expression $$\hat g(X) = (g_{ij} X^i)\varepsilon^j.$$Thus the matrix of $\hat g$ in any local frame is the same as the matrix of $g$ itself.

Given a vector field $X$, it is standard practice to denote the components of the covector field $\hat g(X)$ by  $$X_j := g_{ij} X^i, $$so that $$\hat g(X) = X_j \varepsilon^j,$$and we say that $\hat g(X)$ is obtained from $X$ by *lowering an index*. With this in mind, the covector field $\hat g(X)$ is denoted by $X^\flat$ and called $X$ *flat*, borrowing the musical notation for lowering a tone.

Because the matrix $(g_{ij})$ is nonsingular at each point, the map $\hat g$ is invertible, and the matrix $\hat g^{-1}$ is just the inverse matrix of $(g_{ij})$. We denote this inverse matrix by $(g^{ij})$, so that $$g^{ij}g_{jk} = g_{kj}g^{ij}= \delta^i_k.  $$The symmetry of $g_{ij}$ easily implies that $(g^{ij})$ is also symmetric in $i$ and $j$. In terms of a local frame, the inverse map $\hat g^{-1}$ is given by $$\hat g^{-1}(\omega) = \omega^i E_i, $$where$$\omega^i = g^{ij} \omega_j. $$If $\omega$ is a covector field, the vector field $\hat g^{-1}(\omega)$ is called $\omega$ *sharp* and denoted by $\omega^\sharp$ , and we say that it is obtained from $\omega$ by *raising an index*. 

This is just the vector bundle versions of the [[Correlations, Musical Isomorphisms|musical isomorphisms]].

# The Gradient

The most important use of the sharp operation is to reinstate the [[The Gradient|gradient]] as vector field on Riemannian manifolds. For any smooth real-valued function $f$ on a Riemannian manifold $(M, g)$, we define the vector field called the *gradient* of $f$ by $$\text{grad }f := (df)^\sharp= \widehat g^{-1}(df).$$We see that for any $X\in\mathcal T(M)$ it satisfies $$\langle \text{grad }f, X\rangle _g = df (X) = Xf, $$equivalently, $$\langle \text{grad }f, \cdot \rangle_g = df,$$and has the local basis expression $$\text{grad }f= (g^{ij} E_i f) E_j. $$Thus is $(E_i)$ is an orthonormal frame, then $\text{grad }f$ is the vector field whose components are the same as the components of $df$. 

**Prop:** Let $(M,g)$ be a Riemannian manifold, and let $f\in\mathcal C^\infty(M)$. 
- For any $p\in M$, among all unit vectors $X\in T_pM$, the directional derivative $Xf$ is greatest when $X$ points in the same direction as $\text{grad }f|_p$, and the length of $\text{grad }f|_p$ is equal to the value of the directional derivative in that direction.
- If $p$ is a regular point of $f$, then $\text{grad }f|_p$ is normal to the level set of $f$ through $p$. 

**Prop:** Let $(M,g)$ be a Riemannian manifold. If $S\subseteq M$ is a regular level set of a smooth function $\Phi: M \to \Bbb R^k$, then the normal bundle $NS$ is trivial. 

The way we actually build the global frame is fairly simple. since $d\Phi_p: T_p M \to T_{\Phi(p)} \Bbb R^k$ is surjective then we know that the the differential of the component functions $d\Phi_1,\dots, d\Phi_k$ actually behaves as the basis for the annihilator of $T_pS$, and thus $\text{grad }\Phi_1|_p,\dots, \text{grad }\Phi_k|_p$ is a linearly independent that spans $N_pS$. We can turn this into a global frame ${p\mapsto (\text{grad }\Phi_1|_p,\dots, \text{grad }\Phi_k|_p)}$, which is what we wanted. 

The proof highlights that [[Tangent Spaces and Vector Fields on Submanifolds#^4260d8|Lagrange multipliers for manifolds]] is equivalent to a regular level set of a smooth manifold has a trivial normal bundle. 

**Prop:** Suppose $(M, g)$ is a Riemannian manifold, $f\in \mathcal C^\infty(M)$ and $X\in \mathfrak X(M)$ is a nowhere-vanishing vector field. We see that $X = \text{grad }f$ iff $Xf = \|X\|_g^2$ and $X$ is orthogonal to the level sets of $f$ at all regular points of $f$. 

**Prop:** Let $M$ be a compact smooth $n$-manifold, and suppose $f$ is a smooth real-valued function on $M$ that has only finitely many critical points $\{p_1,\dots, p_k\}$, with corresponding critical values $\{c_1,\dots, c_k\}$ labelled so that $c_1 \le \dots \le c_k$. For any $a< b\in \Bbb R$, we define $M_a := f^{-1}\{a\}$, $M_{[a,b]} := f^{-1}[[a, b]]$, and $M_{(a, b)} := f^{-1}[(a,b)]$. If $a$ and $b$ are regular values, then $M_a$ and $M_b$ are embedded hypersurfaces in $M$, $M_{(a,b)}$ is an open submanifold, and $M_{[a,b]}$ is a regular domain. 
- If we choose a Riemannian metric on $M$, let $X$ be the vector field $X := \text{grad }f/|\text{grad }f|^2_g$ on $M\setminus\{p_1,\dots, p_k\}$, and let $\theta$ be the flow of $X$. Then $f(\theta_t(p)) = f(p)+t$ whenever $\theta_t(p)$ is defined. 
- Let $[a,b] \subseteq \Bbb R$ be a compact interval containing no critical values of $f$. Then $\theta$ restricts to a diffeomorphism from $[0, b-a]\times M_a$ to $M_{[a, b]}$. 

**Cor:** Suppose $M$ is a smooth manifold that admits a proper smooth function $f: M \to \Bbb R$ with no critical points. Then $M$ is diffeomorphic to $N \times \Bbb R$ for some compact smooth manifold $N$. 

# Tensors

We apply the flat and sharp operators to tensors of any rank, in any index position, to convert tensors from covariant to contravariant and vice versa.

**Def:** If $F$ is any $(k, l)$-tensor and $i\in\{1,\dots, k+l\}$ is any covariant index position for $F$, we can form a new tensor $F^\sharp$ of type $(k+1, l-1)$ by setting  $$F^\sharp (\alpha_1,\dots, \alpha_{k+l}) = F(\alpha_1,\dots, \alpha_{i-1},\alpha^\sharp_i, \alpha_{i+1},\dots, \alpha_{k+l}) $$whenever $\alpha_1,\dots, \alpha_{k+l}$ are the vectors or covectors as appropriate. In any local frame, the components of $F^\sharp$ are obtained by multiplying the components of $F$ by $g^{kl}$ and contracting one of the indices of $g^{kl}$ with the $i$th index of $F$. Similarly, if $i$ is a contravariant index position, we can define a $(k-1, l+1)$-tensor $F^\flat$ by $$F^\flat (\alpha_1,\dots, \alpha_{k+l}) = F(\alpha_1,\dots, \alpha_{i-1},\alpha^\flat_i, \alpha_{i+1},\dots, \alpha_{k+l}).$$In components, it is computed by multiplying by $g_{kl}$ and contracting. 

To avoid overly cumbersome notation, we use the symbols $F^\sharp$ and $F^\flat$ without explicitly specifying which index position the sharp or flat operators is to be applied to. 

**Def:** If $h$ is any covariant $k$-tensor field on a Riemannian manifold with $k\ge 2$, we can raise one of its indices, for example the last one, and obtain a $(1, k-1)$-tensor $h^\sharp$. The [[Tensor Product of Linear Functions#^4e8587|trace]] of $h^\sharp$ is thus a well-defined covariant $(k-2)$-tensor field. We define the *trace of $h$ with respect to $g$* as $$\text{tr}_g(h) := \text{tr}(h^\sharp).  $$Sometimes we sat wish to raise an index other than the last, or take the trace on a pair of indices other than the last covariant and contravariant ones. In each such case, we will say in words what is meant.

The most important case is that of covariant $2$-tensor field, In this case, $h^\sharp$ is a $(1,1)$-tensor field, which can be regarded as an endomorphism field, and $\text{tr}_g(h)$ is just the ordinary trace of this endomorphism field. In terms of a basis this is $$\text{tr}_g(h) = h^i_i = g^{ij} h_{ij}.$$ In particular, in an orthonormal frame is the ordinary trace of the matrix $(h_{ij})$: but if the frame is not orthonormal, then this trace is different from the ordinary trace. 

**Obs:** If $g$ is a Riemannian metric on $M$ and $(E_i)$ is a local frame on $M$, there is a potential ambiguity about what the expression $(g^{ij})$ represents: we have it defined to mean the inverse matrix of $(g_{ij})$, but one could also interpret it as the components of the contravariant $2$-tensor field $g^{\sharp \sharp}$ obtained by raising both of the indices of $g$. We actually see that these two interpretations are the same. 

**Def:** Suppose $g$ is a Riemannian metric on $M$, and $x\in M$. We can define an inner product on the cotangent space $T^*_x M$ by  $$\langle \omega, \eta\rangle_g := \langle\omega^\sharp, \eta^\sharp\rangle_g. $$It is easy to compute and to obtain $$\langle \omega, \eta\rangle = g^{ij} \omega_i \eta_j.$$
**Prop:** Let $(M, g)$ be a Riemannian manifold with or without boundary, let $(E_i)$ be a local frame for $M$, and let $(\varepsilon^i)$ be its dual coframe. The following are equivalent.
- $(E_i)$ is orthonormal.
- $(\varepsilon^i)$ is orthonormal.
- $(\varepsilon^i)^\sharp = E_i$ for each $i$.

**Prop:** Let $(M,g )$ be an $n$-dimensional Riemannian manifold with or without boundary. There is a unique smooth fibre metric on each tenser bundle $T^{(k, l)} (TM)$ with the property that if $\alpha_1,\dots, \alpha_{k+l}$, $\beta_1,\dots, \beta_{k+l}$ are vectors or covectors fields as appropriate, then $$\langle \alpha_1\otimes \cdots \otimes \alpha_{k+l}, \beta_1 \otimes \dots\otimes \beta_{k+l}\rangle = \prod_{i = 1}^{k+l} \langle \alpha_i, \beta_i\rangle. $$With this inner product, if $(E_1,\dots, E_n)$ is a local orthonormal frame for $TM$ and $(\varepsilon^1,\dots, \varepsilon^n)$ is the corresponding dual coframe, then the collection of tensor fields $E_{i_1} \otimes \dots E_{i_k}\otimes \varepsilon^{j_1}\otimes\dots\otimes \varepsilon^{j_l}$ as all the indices range from $1$ to $n$ forms a local orthonormal frame for $T^{(k, l)}(T_pM)$. In terms of any frame, this fibre metric satisfies$$\langle F, G \rangle = g_{i_1 r_1} \dots g_{i_k r_k} g^{j_1 s_1} \dots g^{j_l s_l} F^{i_1 \dots i_k}_{j_1 \dots j_l} G^{r_1 \dots r_k}_{s_1 \dots s_l} .$$ If $F$ and $G$ are both covariant, this can be written $$\langle F, G\rangle = F_{j_1,\dots, j_l} G^{j_1,\dots, j_l}, $$where the last factor on the right represents the components of $G$ with all of its indices raised: $$G^{j_1,\dots, j_l} = g^{j_1, s_1}\dots g^{j_l, s_l} G_{s_1,\dots, s_l}. $$

