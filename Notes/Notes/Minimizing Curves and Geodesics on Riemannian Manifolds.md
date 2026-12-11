---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]], [[Variational Calculus]]
Links: [[Geodesics and Parallel Transport on Smooth Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[The Exponential Map on Riemannian Manifolds]], [[Normal Neighbourhoods on Riemannian Manifolds]], [[Riemannian Metrics on Smooth Manifolds]]

**Def:** Let $(M, g)$ be a Riemannian manifold. An admissible curve $\gamma$ in $M$ is said to be a *minimizing curve* if $L_g(\gamma)\le L_g(\tilde\gamma)$ for every admissible curve $\tilde\gamma$ with the same endpoints.

**Def:** Given intervals $I, J \subseteq \Bbb R$, a continuous map $\Gamma: I\times J\to M$ is called a *one-parameter family or curves*. Such a family defines two collections of curves in $M$: The *main curves* ${\Gamma_s(t) = \Gamma(s, t)}$ defined for $t\in I$ by holding $s$ constant, and the *transverse curves* ${\Gamma^{(t)}(s) = \Gamma(s, t)}$ defined for $s\in J$ by holding $t$ constant. 

If such a family $\Gamma$ is continuously differentiable, or smooth, we denote the velocity vectors of the main and transverse curves by $$\partial_t \Gamma(s, t) := (\Gamma_s)'(t) \in T_{\Gamma(s, t)} M, \qquad \partial_s \Gamma(s, t) := (\Gamma^{(t)})'(s)\in T_{\Gamma(s, t)} M. $$Each of these is an example of a *vector field along $\Gamma$,* which is a continuous map ${V: I \times J \to TM}$ such that $V(s, t)\in T_{\Gamma(s, t)} M$ for each $(s, t)$.

A one-parameter family $\Gamma$ is called an *admissible family of curves* if
- its domain is of the form $J \times[a, b]$ for some open interval $J$;
- there is a partition $(a_0, \dots, a_k)$ of $[a,b]$ such that $\Gamma$ is smooth on each rectangle of the form $J\times[a_{i-1}, a_i]$; and
- $\Gamma_s(t) = \Gamma(s, t)$ is an admissible curve for each $s\in J$.
Every such partition is called an *admissible partition for the family.*

**Def:** If $\gamma: [a,b]\to M$ is a given admissible curve, a *variation of $\gamma$* is an admissible family of curves $\Gamma: J\times [a,b]\to M$ such that $J$ is an open intercal containing $0$ and $\Gamma_0 = \gamma$. It is called a *proper variation* if in addition, all the main curves have the same starting and ending points: $\Gamma_s(a) = \gamma(a)$ and $\Gamma_s(b) = \gamma(b)$ for all $s\in J$.

**Obs:** In the case of the admissible family, the transverse curves are smooth on $J$ for each $t$, but the main curves are in general only piecewise regular. Thus the velocity vector fields $\partial_s \Gamma$ and $\partial_t \Gamma$ are smooth on each rectangle $J \times [a_{i-1}, a_i]$, but not generally on the whole domain.

**Def:** If $\Gamma$ is an admissible family, a *piecewise smooth vector field along $\Gamma$* is a continuous vector field along $\Gamma$ whose restriction to each rectangle $J \times [a_{i-1}, a_i]$ is smooth for some admissible partition $(a_0,\dots, a_k)$ for $\Gamma$. 

**Obs:** We see that $\partial_s \Gamma$ is  always a piecewise smooth vector field, if $\Gamma$ is an admissible family. 

**Def:** If $\Gamma$ is a variation of $\gamma$, the *variation field of $\Gamma$* is the piecewise smooth vector field ${V(t) = \partial_s \Gamma(0, t)}$ along $\gamma$. We say that the vector field $V$ along $\gamma$ is *proper*if $V(a) = 0$ and ${V(b) = 0}$. 

**Obs:** We see that the variation field of every proper variation is itself proper.

**Lemma:** If $\gamma$ is an admissible curve and $V$ is a piecewise smooth vector field along $\gamma$ then $V$ is the variation field of some variation of $\gamma$. If $V$ is proper, then variation can be taken to be proper as well.

If $V$ is a piecewise smooth vector field along $\Gamma$, we can compute the covariant derivative of $V$ either along the main curves (at points where $V$ is smooth) or along the transverse curves; the resultung vector fields along $\Gamma$ are denoted by $D_t V$ and $D_s V$.

**Symmetry Lemma:** Let $\Gamma: J \times [a,b]\to M$ be an admissible family of curves in a Riemannian manifold. On every rectangle $J \times [a_{i-1}, a_i]$ where $\Gamma$ is smooth, $$D_s \partial_t \Gamma  = D_t \partial_s \Gamma.$$
### Minimizing Curves Are Geodesics

**Th (First Variation Formula):** Let $(M,g )$ be a Riemannian manifold. Suppose $\gamma:[a,b]\to M$ is a unit-speed admissible curve, $\Gamma: J \times[a,b]\to M$ is a variation of $\gamma$, and $V$ is its variation field. Then $L_g(\Gamma_s)$ is a smooth fucntion of $s$ and $$\left.\frac{d}{ds}\right|_{s= 0} L_g(\Gamma_s) = -\int_a^b \langle V, D_t\gamma'\rangle \, dt - \sum_{i = 1}^{k-1} \langle V(a_i), \Delta_i \gamma'\rangle + \langle V(b), \gamma'(b)\rangle - \langle V(a), \gamma'(a)\rangle, $$where $(a_0, \dots, a_k)$ is an admissible partition for $V$, and for each $i = 1,\dots, k-1,$ ${\Delta_i \gamma' = \gamma'(a_i^+) - \gamma(a_i^-)}$ is the 'jump' in the velocity vector field $\gamma'$ at $a_i$. In particular, if $\Gamma$ is a proper variation, then $$\left.\frac{d}{ds}\right|_{s= 0} L_g(\Gamma_s) = -\int_a^b \langle V, D_t\gamma'\rangle \, dt - \sum_{i = 1}^{k-1} \langle V(a_i), \Delta_i \gamma'\rangle.$$

**Th:** In a Riemannian manifold, every minimizing curve is a geodesic when it is given a unit-speed parametrisation. 

**Cor:** A unit-speed admissible curve $\gamma$ is a critical point for $L_g$ iff it is a geodesic.

## Geodesics are Locally Minimizing

**Def:** Let $(M, g)$ be a Riemannian manifold. A regular, or piecewise regular, curve $\gamma: I \to M$ is said to be *locally minimizing* if every $t_0\in I$ has a neighbourhood $I_0\subseteq I$ such that $a, b\in I_0$ with $a< b$, the restriction of $\gamma$ to $[a,b]$ is minimizing.

**Lemma:** Every minimizing admissible curve segment is locally minimizing.

**Prop:** Let $(M, g)$ be a Riemannian manifold. Suppose $p\in M$ and $q$ is contained in a geodesic ball around $p$. Then, up to reparametrisation, the radial geodesic from $p$ to $q$ is the unique minimizing curve in $M$ from $p$ to $q$. 

**Cor:** Let $(M, g)$ be a connected Riemannian manifodl and $p\in M$. Within every open or closed geodesic ball around $p$, the radial distance function $r(x)$ is equal to the Riemannian distance from $p$ to $x$ in $M$.

**Cor:** In a connected Riemannian manifold, every open or closed geodesic ball is also an open or closed metric ball of the same radius, and every geodesic sphere is a metric sphere of the same radius. 

**Notation:** We can use the new notation.
- $B_c(p) = B_M(p, c) := \exp_p[B_c(0)]$, 
- $\overline B_c(p) = \overline B_M(p, c) := \exp_p[\overline B_c(0)]$, and 
- $S_c(p) = S_M(p, c) := \exp_p[\partial B_c(0)]$.
This is because of the correspondence betweeen the metric balls, and geodesic balls. 

**Lemma:** Let $(M, g)$ be a Riemennian manifolds, and let $p\in M$ and $v, w\in T_p M$, then $$\lim_{t \to 0} \frac{d_g(\exp_p tv, \exp_p tw)}{t} = \|v-w\|_g. $$
**Myers-Steenrod Lemma:** Suppose $(M,g )$ and $(\widetilde M, \tilde g)$ are connected Riemannian manifolds, and ${\varphi: M \to\widetilde M}$ is a surjective metric isometry. Then $\varphi$ is a smooth Riemannian isometry. 