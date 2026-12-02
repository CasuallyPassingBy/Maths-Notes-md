---
tags:
  - DifferentialGeometry
---
Subjects: [[Differential Geometry]]
Links: [[Local and Global Sections of Vector Bundles]], [[Vector Bundles on Smooth Manifolds]], [[Differential Forms on Smooth Manifolds]]

**Def:** Let $M$ be a smooth manifold and $E\to M$ be a smooth vector bundle over $M$. An *$E$-differential form* of degree $k$ is a smooth section of the [[Vector Bundles on Smooth Manifolds#Tensor Bundles|tensor product bundle]] of $E$ with $\bigwedge^{\!k} (T^*M)$. The space of such forms is denoted by $$\Omega^k(M, E) := \Gamma\left({\textstyle \bigwedge}^{\!k} T^*M \otimes E\right) $$By convention, an $E$-valued $0$-form is just a section of the bundle $E$. That is, $$\Omega^0(M, E) := \Gamma(E). $$
**Obs:** We can interpret an $E$-valued differential form as a bundle homomorphism $$TM \otimes \dots\otimes TM \to E $$which is alternating. 

**Def:** Let $V$ be a fixed vector space. A *$V$-differential form* of degree $k$ is a differential form of degree $k$ with values in the trivial bundle $M\times V$. The space of such forms is denoted $\Omega^k(M, V)$. When $V =\Bbb R$ one recovers the definition of an ordinary differential form. 

Just as for ordinary differential forms, we can define a wedge product of vector-valued forms.

**Def:** Let $M$ be a smooth manifold, and let $E_1, E_2\to M$ be a smooth vector valued forms. The wedge product of an $E_1$-valued $p$-form with an $E_2$-valued $q$-form is naturally an $(E_1\otimes E_2)$-valued $(p+q)$-form: $$\wedge: \Omega^p (M, E_1) \times \Omega(M, E_2) \to \Omega^{p+q}(M, E_1\otimes E_2). $$The definition is just as for ordinary forms with the exception that real multiplication is replaced with the tensor product: $$(\omega\wedge\eta)(v_1,\dots, v_{p+q}):= \frac1{p!q!}\sum_{\sigma\in S_{p+q}}\text{sgn}(\sigma)\, \omega(v_{\sigma(1)}, \dots, v_{\sigma(p)})\otimes \eta(v_{\sigma(p+1)},\dots, v_{\sigma(p+q)} ). $$
**Prop:** In terms of local frames $\{e_\alpha\}$, and $\{l_\beta\}$ for $E_1$ and $E_2$ respectively, the wedge product of an $E_1$-valued $p$-form $\omega = \omega^\alpha e_\alpha$, and $E_2$-valued $q$-form $\eta= \eta^\beta l_\beta$ is $$\omega\wedge \eta = \sum_{\alpha, \beta} (\omega^\alpha\wedge \eta^\beta)(e_\alpha\otimes l_\beta), $$where $\omega^\alpha \wedge\eta^\beta$ is the ordinary wedge product of $\Bbb R$-valued forms.

**Cor:** For $\omega\in \Omega^p(M)$ and $\eta\in\Omega^q(M, E)$ one has the usual commutativity relation $$\omega\wedge\eta = (-1)^{pq}\eta\wedge \omega. $$
We see that, in general, the wedge product of two $E$-valued forms is not another $E$-valued form, but rather an $(E\otimes E)$-valued form. 

**Def:** If $E\to M$ is a smooth algebra bundle whose fibres are associative and commutative algebtas with a multiplication map $\mu:E\otimes E\to E$ we can define a *modified wedge product* $\wedge_E$ by composing the standard wedge prodct with $\mu$: $$\omega\wedge_E \eta := \mu(\omega\wedge\eta). $$
With this product, $$\Omega(M, E) := \bigoplus_{k = 0}^{\dim M} \Omega^k(M, E)$$becomes a graded-commutative associative alegbra. 

# Exterior Derivative
**Def:** For any vector space $V$ there is a natural exterior derivative on the space of $V$-valued forms. This is just the ordinary exterior derivative acting component-wise relative to any bassis of $V$. Explicitely, if $\{e_\alpha\}$ is a basis for $V$ then the differential of a $V$-valued $k$-form $\omega = \omega^\alpha e_\alpha$ is given by $$d\omega = (d\omega^\alpha)e_\alpha. $$
**Prop:** The exterior derivatives on $V$-valued forms is completely characterised by the relations
- $d(\omega+\eta) = d\omega+d\eta$.
- $d(\omega\wedge\eta) = d\omega \wedge\eta + (-1)^k\omega d\eta$, when $\omega$ is a $k$-form.
- $d(d\omega) = 0$.

**Prop:** If $M$ is a smooth manifold, and $E\to M$ is a flat smooth vector bundle over $M$ then we can define the exterior derivative on $E$-valued forms for the trivial vector bundles on its trivialisations. 