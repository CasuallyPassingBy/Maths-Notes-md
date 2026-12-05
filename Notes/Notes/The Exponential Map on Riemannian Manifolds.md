---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[The Levi-Civita Connection on Riemannian Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]], [[Orthogonal Group]]

Throughout this note, we let $(M, g)$ be a Riemannian or pseudo-Riemannian $n$-manifold, endowed with its Levi-Civita connection. We know that for each initial point $p\in M$ and each initial velocity vector $v\in T_p M$ determine a unique maximal geodesic $\gamma_v$. 

**Rescaling Lemma:** For every $p\in M$, $v\in T_p M$, and $c, t\in \Bbb R$, $$\gamma_{cv}(t) = \gamma_v(ct) $$whenever either side is defined

**Def:** The assignment $v\mapsto \gamma_v$ defines a map from $TM$ to the set of geodesics in $M$. More importantly, by virtue of the rescaling lemma, it allows us to define a map from the tangent bundle to $M$ itself, which sends each line through the origin in $T_p M$ to a geodesic.

Define a subset $\mathcal E\subseteq TM$, the *domain of the exponenitial map* by $$\mathcal E := \{v\in TM \mid \gamma_v \text{is defined on an interval containing }[0, 1]\}, $$and then define the *exponential map* $\exp: \mathcal E\to M$ by $$\exp(v) = \gamma_v(1). $$For each $p\in M$, the *restricted exponential map at $p$*, denoted $\exp_p$, is the restriction of $\exp$ to the set $\mathcal E_p = \mathcal E\cap T_p M$.

**Properties of the Exponential Map:** Let $(M, g)$ be a Riemannian or pseudo-Riemannian manifold, and let $\exp:\mathcal E\to M$ be its exponential map.
- $\mathcal E$ is an open subset of $TM$ containing the image of the zero section, and each set $\mathcal E_p \subseteq T_p M$ is [[Normed Vector Spaces#^525c9d|star-shaped]] with respect to $0$. 
- For each $v\in TM$, the geodesic $$\gamma_v(t) = \exp(tv)$$for all $t$ such that either side is defined.
- The exponential map is smooth.
- For each point $p\in M$, the differential $d(\exp_p)_0: T_0(T_p M)\cong T_p M\to T_p M$ is the identity map of $T_p M$, under the usual identification of $T_0(T_p M)$ with $T_p M$. 

**Naturality of the Exponential Map:** Suppose $(M, g)$ and $(\widetilde M, \widetilde g)$ are Riemannian or psuedo-Riemannian manifolds and $\varphi: M\to \widetilde M$ is a local isometry. Then for every $p\in M$, the following diagram
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     \mathcal E_p\arrow[r, "d\varphi_p"]\arrow[d, "\exp_p"'] & \widetilde{\mathcal E}_{\varphi(p)}\arrow[d, "\exp_{\varphi(p)}"] \\
     M \arrow[r, "\varphi"]& \widetilde M,
   \end{tikzcd}
\end{document}
```
where $\mathcal E_p\subseteq T_p M$ and $\widetilde{\mathcal E}_{\varphi(p)}\subseteq T_{\varphi(p)} \widetilde M$ are the domains of the restricted exponential maps $\exp_g,$ with respect to $g$, and $\exp_{\varphi(p)},$ with resspect to $\widetilde g$, respectively. 

**Prop:** Let $(M, g)$ and $(\widetilde M, \tilde g)$ be a Riemannian or psuedo-Riemannian manifolds, with $M$ connected. Suppose $\varphi, \psi: M \to \widetilde M$ are local isometries such that for some point $p\in M$, we have $\varphi(p) = \psi(p)$ and $d\varphi_p = d\psi_p$. Then $\varphi = \psi$.

**Th:** Suppose $M$ is a connected $n$-dimensional Riemannian manifold, and $G$ is a Lie group acting isometrically and effectively on $M$. Then $$\dim G \le \frac{n(n+1)}{2}.$$ 
**Th:** Let $G$ be a Lie group and $\frak g$ its Lie algebra. Suppose $g$ is a bi-invariant metric on $G$, and $\nabla$ be its [[The Levi-Civita Connection on Riemannian Manifolds|Levi-Civita connection]]. We see that if $X$ and $Y$ are left-invariant vector fields, then $$\nabla_XY  = \frac12[X, Y].$$Additionally, the geodesics of $g$ starting at the identity are exactly the one-paramenter subgroups. We see that the restricted [[The Exponential Map on Riemannian Manifolds|exponential of Riemannian manifolds]] at the identity coincides with the [[The Exponential Map on Lie Groups|Lie group exponential]] $\exp^G:\mathfrak g\to G$.

**Prop:** If $G$ is a connected compact Lie group, then the [[The Exponential Map on Lie Groups|Lie group exponential]] map of $G$ is surjective. 