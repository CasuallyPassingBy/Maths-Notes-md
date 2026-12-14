---
tags:
  - RiemannianGeometry
---
Subjects: [[Differential Geometry]], [[Riemannian Geometry]]
Links: [[Metric Spaces]], [[Riemannian Metrics on Smooth Manifolds]], [[Rectifiable Curves]], [[Rectifiable Curves in Rn]], [[Integration on Riemannian Manifolds]]

**Def:** Without further qualifications, a *curve* in $M$ always means *parametrised curve*, that is, a continuous map $\gamma:I \to M$, where $I\subseteq \Bbb R$ is some interval. To say that $\gamma$ is a *smooth curve* is to say that it is smooth as a map from the manifold $I$ to $M$. A *curve segment* is a curve whose domain is a compact interval. 

A smooth curve $\gamma:I \to M$ has a well-defined velocity $\gamma'(t)\in T_{\gamma(t)} M$ for each $t\in I$. We say that $\gamma$ is a *regular curve* if $\gamma'(t) \neq 0$ for $t\in I$. 

If $[a,b]\subseteq \Bbb R$ is a closed bounded interval, a *partition of $[a,b]$* is a finite sequence $(a_0, \dots, a_k)$ of real numbers such that $a = a_0 <a_1\dots <a_k = b$. Each interval $[a_{i-1}, a_i]$ is called a *subinterval of the partition*. If $M$ is a smooth manifold with or without boundary, a continuous curve segment $\gamma:[a,b]\to M$ is said to be *piecewise regular* if there exists a partition $(a_0, \dots, a_k)$ of $[a,b]$ such that $\gamma|_{[a_{i-1}, a_i]}$ is a regular curve segment for $i = 1,\dots k$. For brevity, we refer to a piecewise regular curve segment as an *admissible curve*, and any partition $(a_0, \dots, a_k)$ such that $\gamma|_{[a_{i-1}, a_i]}$ is smooth for each $i$ an *admissible partition of $\gamma$*. We also consider any map $\gamma:\set{a}\to M$ to be an admissible curve.

Suppose that $\gamma$ is an admissible curve and $(a_0, \dots, a_k)$ is an admissible partition for it. At each intermediate partition points $a_1,\dots, a_{k-1}$, there are two one-sided velocities vectors, which we denote $$\gamma'(a_i^-) = \lim_{t\to a_i^-} \gamma'(t) \qquad \gamma'(a_i^+) = \lim_{t\to a_i^+} \gamma'(t)$$They are both nonzero, but they need not be equal.

**Def:** If $\gamma: I \to M$ is a smooth curve, we define a *reparametrization of $\gamma$* to be a curve of $\tilde \gamma := \gamma \circ \varphi: I'\to M$, where $I'\subseteq \Bbb R$ is another interval and $\varphi: I'\to I$ is a diffeomorphism. Because intervals are connected, $\varphi$ is strictly increasing or strictly decreasing on $I'$. We say that $\tilde \gamma$ is a *forward reparametrization* if $\varphi$ is increasing, and a *backward reparametrization* if it is decreasing. 

**Def:** For an admissible curve $\gamma:[a,b]\to M$, we define a *reparametrization* of $\gamma$ a little bit more broadly, as a curve of the form $\tilde\gamma=\gamma\circ\varphi$, where $\varphi:[c,d] \to [a, b]$ is a homeomorphism for which there is a partition $(c_0, \dots, c_k)$ of $[c,d]$ such that the restriction of $\varphi$ to each subinterval $[c_{i-1}, c_i]$ is a diffeomorphism onto its image.

**Def:** If $\gamma:[a,b] \to M$ is an admissible curve segment, the *length of $\gamma$* is $$L_g(\gamma) = \int_a^b \|\gamma'(t)\|_g\, dt.$$The integrand is bounded and continuous everywhere on $[a,b]$ except possibly at the finitely many points where $\gamma$ is not smooth, so this integral is well defined. The length of a curve whose domain is not compact is just the supremum of the lengths of its restrictions to compact subintervals. 

**Properties of Lengths:** Suppose $(M, g)$ is a Riemannian manifold with or without boundary, and $\gamma:[a,b]\to M$ be an admissible curve.
- *Additivity of Length:* If $a<c<b$, then $$L_g(\gamma) = L_g(\gamma|_{[a,c]}) + L_g(\gamma|_{[c,b]}).$$
- *Parameter Independence:* If $\widetilde\gamma$ is a reparametrisation of $\gamma$, then $L_g(\widetilde \gamma) = L_g(\gamma)$. 
- *Isometry Invariance:* If $(M, g)$ and $(\widetilde M, \tilde g)$ are Riemannian manifolds (with or without boundary) and $\varphi: M \to \widetilde M$ is a local isometry, then $L_g(\gamma) = L_\tilde g(\varphi\circ \gamma)$. 

**Prop:** Suppose $(M, g)$ and $(\widetilde M, \tilde g)$ are connected Riemannian manifolds, and $\varphi: M \to \widetilde M$ is a local isometry. Then $d_\tilde g(\varphi(x), \varphi(y)) \le d_g(x,y)$ for all $x, y\in M$. 

**Def:** Suppose $\gamma:[a,b] \to M$ is an admissible curve. The *arc-length function of $\gamma$* is the function $s: [a,b] \to \Bbb R$ defined by $$s(t) := L_g(\gamma|_{[a,t]}) = \int_a^t \|\gamma'(u)\|_g\, du. $$It is continuous everywhere, and it follows that it is smooth wherever $\gamma$ is, with derivative $s'(t) = \|\gamma'(t)\|_g$.

**Def:** If $\gamma: I \to M$ is any smooth curve, we define the *speed of $\gamma$* at any time $t\in I$ to be the scalar $\|\gamma'(t)\|_g$. We say that $\gamma$ is a *unit-speed curve* if $\|\gamma'(t)\|_g = 1$ for all $t$, and a *constant-speed curve* if $\|\gamma'(t)\|_g$ is constant. If $\gamma$ is piecewise smooth, we say that $\gamma$ has unit speed if $\|\gamma'(t)\| = 1$ whenever $\gamma$ is smooth.

**Def:** If $\gamma:[a,b] \to M$ is a unit-speed admissible curve, then its arc-length function has the simple form $s(t) = t-a$. If, in addition, its parameter interval is of the form $[0, b]$ for some $b>0$, then the arc-length function is $s(t) = t$. For this reason, a unit-speed admissible curve whose parameter interval is of the form $[0, b]$ is said to be *parametrised by arc length*. 

**Prop:** Suppose $(M, g)$ is a Riemannian manifold with or without boundary.
- Every regular curve in $M$ has a unit-speed forward reparametrisation.
- Every admissible curve in $M$ has a unique forward reparametrisation by arc length. 

## The Riemannian Distance Function

**Def:** Suppose $(M, g)$ is a connected Riemannian manifold. For any $p, q\in M$, the *Riemannian distance function from $p$ to $q$*, denoted by $d_g(p, q)$, is defined to be the infimum of $L_g(\gamma)$ over all piecewise smooth curve segments from $p$ to $q$. 

**Prop:** If $M$ is a connected smooth manifold with or without boundary then any two points of $M$ can be joined by an admissible curve.

**Prop:** If $(M, g)$ and $(\widetilde M, \widetilde g)$ are connected Riemannian manifolds and $\varphi:M \to \widetilde M$ is an isometry, then $d_{\widetilde g}(\varphi(p), \varphi(q)) = d_g(p,q)$ for all $p, q\in M$. 

**Prop:** Let $(M, g)$ is a compact Riemannian manifold and $p,q\in M$, If there is a piecewise smooth curve segment connecting $p$ and $q$, then there exists a piecewise smooth curve segment $\gamma$ joining $p$ and $q$ that satisfy$$L_g(\gamma) = d_g(p, q).$$In other words, the infimum in the definition of the Riemannian distance is attained. 

**Lemma:** Let $g$ be any Riemannian metric on an open set $U\subseteq \Bbb R^n$. For any compact $K\subseteq U,$ then there exists positive constants $c, C$ such that for all $x\in K$ and all $v\in T_x\Bbb R^n$, $$c\|v\|_{\overline g}\le  \|v\|_g \le C\|v\|_{\overline g}, $$where $\overline g$ is the Euclidean metric. 

**Lemma:** Let $(M, g)$ be a Riemannian manifold with or without boundary and let $d_g$ be its Riemannian distance function. Suppose $U$ is an open subset of $M$ and $p\in U$. Then $p$ has a coordinate neighbourhood $V\subseteq U$ with property that there are positive $C, D$ satisfying the following inequalities.
- If $q\in V$, then $d_g(p, q) \le Cd_\tilde g(p, q)$, where $\tilde g$ is Euclidean metric on the given coordinates on $V$.
- If $q\in M\setminus V$, then $d_g(p,q )\ge D$.

**Riemannian Manifolds as Metric Spaces:** Let $(M, g)$ be a connected Riemannian manifold. With the Riemannian distance function, $M$ is a metric space whose metric topology is the same as the original manifold topology. 

As a consequence of this theorem, all of the terminology of metric spaces can be carried over to connected Riemannian manifolds. Thus, a connected Riemannain manifold $(M, g)$ is said to be *complete*, and $g$ is said to be a *complete Riemannian metric*, if $(M, d_g)$ is a [[Complete Metric Spaces|complete metric space]]; and a subset $B\subseteq M$ is said to be *bounded* if there exists a constant $K$ such that $d_g(x, y)\le K$ for all $x, y\in B$; if this is the case, the *diameter of $B$* is the smallest such constant$$\text{diam}(B) := \sup\{d_g(p, q) \mid p, q\in B\}. $$
**Cor:** Every smooth manifold with or without boundary is metrizable, 

**Prop:** Suppose $g = f(t) dt^2$ is a Riemannian metric on $\Bbb R$. Then $g$ is complete iff both of the following improper integrals diverge: $$\int_0^\infty \sqrt{f(t)}\, dt, \qquad \int_{-\infty}^0\sqrt{f(t)}\, dt.$$
**Prop:** Let $M$ be a connected noncompact smooth manifold and let $g$ be a Riemannian metric on $M$. There exists a positive function $h\in\mathcal C^\infty(M)$ such that the Riemannian metric $\widetilde g = hg$ is complete. 

**Prop:** Suppose $(M, g)$ is connected Riemannian manifold $S\subseteq M$ is a connected embedded submanifold, and $\widetilde g$ is the induce Riemannian metric on $S$.
- $d_{\widetilde g}(p,q) \ge d_g(p, q)$ for $p, q\in S$.
- If $(M, g)$ is complete and $S$ is properly [[Embedded Smooth Submanifolds|embedded]], then $(S, \widetilde g)$ is complete.

**Cor:** Every connected smooth manifold admits a complete Riemannian metric.

**Prop:** Suppose $(M, g)$ is a Riemannian manifold. There is a distance function $d$ on $M$ that induces the given topology and restricts to the Riemannian distance function on each component of $M$.

**Prop:** Let $(M, g)$ be a connected Riemannian manifold. We see that if $\gamma: (-\varepsilon, \varepsilon) \to M$ is any smooth curve, then$$\|\gamma'(0)\|_g = \lim_{t\to 0⁺} \frac{d_g(\gamma(0),\gamma(t))}{t}.$$Additionally, we see that if $g$ and $\widetilde g$ are two Riemannian metrics on $M$ such that ${d_g(p, q) = d_\tilde g(p,q)}$ for all $p, q\in M$, then $g = \tilde g$. 