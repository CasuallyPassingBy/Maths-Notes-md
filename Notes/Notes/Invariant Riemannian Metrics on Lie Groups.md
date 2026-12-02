---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Homogeneous Riemannian Manifolds]], [[Lie Groups]], [[Lie Algebra of a Lie Group]], [[Normal Lie Subgroups]], [[Integration on Lie Groups]], [[Normal Lie Subgroups|Adjoint Representation of Lie Groups]]

**Def:** Let $G$ be a Lie group. A Riemannian metric $g$ on $G$ is said to be *left-invariant* if it is invariant under all left translations: $L_\varphi^*g = g$ for all $\varphi\in G$. Similarly, $g$ is *right-invariant* if it is invariant under all right translations, and *bi-invariant* if it is both left- and right-invariant. 

**Lemma:** Let $G$ be a Lie group and let $\frak g$ be its Lie algebra of left-invariant vector fields.
- A Riemannian metric $g$ on $G$ is left-invariant iff if for all $X, Y\in \frak g$, the function $g(X, Y)$ is constant on $G$.
- The restriction $g\mapsto g_e\in \Sigma^2(T^*_eG)$ together with the natural identification $T_eG\cong \frak g$ gives a bijection between left-invariant Riemannian metrics on $G$ and inner product on $\frak g$. 

Thus all we need to construct a left-invariant metric is choose any inner product on $\frak g$, and define a metric on $G$ by applying that inner product to left-invariant vector fields. Right-invariant metrics can be constructed in a similar way using right-invariant vector fields. 

**Prop:** Let $G$ be a Lie group and $\frak g$ be its Lie algebra. Suppose $g$ is a left-invariant Riemannian metric on $G$, and let $\langle \cdot, \cdot\rangle$ denote the corresponding inner product on $\frak g$ as in the lemma above. Then $g$ is bi-invariant iff $\langle \cdot,\cdot\rangle$ is invariant under the action of $\text{Ad}[G] \subseteq \text{GL}(\mathfrak g)$, in the sense that $$\langle \text{Ad}(\varphi)X, \text{Ad}(\varphi) Y\rangle = \langle X, Y\rangle $$for all $X, Y\in \frak g$ and $\varphi\in G$. We can also consider the infinitesimal generator of this version as$$\langle [X, Y], Z\rangle + \langle Y, [X, Z]\rangle = 0,\quad\text{or equivalently} \quad  \langle[X, Y], Z\rangle = \langle X, [Y, Z]\rangle $$
for all $X, Y, Z\in \frak g$. 

**Def:** Let $V$ is a finite-dimensional real vector space $V$, $\text{GL}(V)$ denotes the Lie group of all invertible linear maps from $V$ to itself. If $H$ is a subgroup $\text{GL}(V)$, an inner product $\langle \cdot,\cdot \rangle$ on $V$ is said to be *$H$-invariant* if $\langle hx, hy\rangle = \langle x, y\rangle$ for all $x, y\in V$ and $h\in H$.

**Lemma:** Suppose $V$ is finite-dimensional real vector space and $H$ is a subgroup of $\text{GL}(V)$. There exists an $H$-invariant product on $V$ iff $H$ has a compact closure on $\text{GL}(V)$.

**Existence of Bi-invariant Metrics:** Let $G$ be a Lie group and $\frak g$ its Lie algebra. Then $G$ admits a bi-invariant metric iff $\text{Ad}[G]$ has compact closure in $\text{GL}(\mathfrak g)$. 

**Cor:** Every compact Lie group admits a bi-invariant Riemannian metric. 

**Obs:** Since every Lie group is parallelizable and, in particular, orientable, the existence of a bi-invariant Riemannian metric implies the existence of a bi-invariant Haar form and a bi-invariant Haar measure. Thus, if a Lie group admits a bi-invariant Riemannian metric then it has a unimodular [[Haar measure]]. 

**Obs:** Another important application is to prove that certain Lie groups do not admit bi-invariant metrics. One way to do this is to note that if $\text{Ad}[G]$ has compact closure in $\text{GL}(\mathfrak g)$, then every orbit of $\text{Ad}[G]$ must be a bounded subset of $\frak g$ with respect to any choice of norm, because it is contained in the image of the compact set $\overline{\text{Ad}[G]}$ under a continuous map of the norm $\varphi\mapsto \varphi(X_0)$ from $\text{GL}(\mathfrak g)$ to $\frak g$. Thus if one can find an element $X_0\in \frak g$ and a subset $S\subseteq G$ such that the elements of the form $\text{Ad}(\varphi)X$ are unbounded in $\frak g$ for $\varphi \in S$, then there is no bi-invariant metric.

**Examples:**
- Every left-invariant metric on an abelian Lie group is bi-invariant, because the adjoint representation is trivial. 
	- Thus the Euclidean metric on $\Bbb R^n$ and the flat metric on $\Bbb T^n$ are both bi-invariant.
- If a metric $g$ on Lie group $G$ is left-invariant, then the induced metric on every Lie subgroups $H\subseteq G$ is easily seen to be left-invariant. Similarly, if $g$ is bi-invariant, then the induced metric on $H$ is bi-invariant. 
- We can show that there is no bi-invariant metric on $\text{SL}(n, \Bbb R)$ for any $n \ge 2$. In addition, this also shows that $\text{GL}(n,\Bbb R)$ admits no bi-invariant metric on $n\ge 2$.
- With $\Bbb S^3$ is regarded as a submanifold of $\Bbb C^2$, the map $$(w, z) \mapsto \begin{pmatrix}w & z \\ -\overline z & \overline w\end{pmatrix} $$gives a diffeomorphism from $\Bbb S^3$ to $\text{SU}(2)$. Under the inverse map, the round metric on $\Bbb S^3$ pulls back to a bi-invariant metric on $\text{SU}(2)$. 
- Let $\mathfrak o(n)$ denote the Lie algebra of $\text O(n)$, identified with the algebra of anti-symmetric $n\times n$ matrices, and define a bilinear form on $\mathfrak o(n)$ by $$\langle A, B\rangle :=\text{tr}(A^\top B). $$This is an $\text{Ad}$-invariant inner product, and thus determines a bi-invariant Riemannian metric on $\text O(n)$.

**Prop:** Given a Lie group $G$, define an action of the product space $G\times G$ on $G$ by ${(\varphi_1,\varphi_2)\cdot \psi = \varphi_1\psi\varphi_2^{-1}}$. We know that this action is transitive, and that the isotropy group of the identity is the diagonal subgroup $\Delta = \{(\varphi, \varphi)\mid \varphi\in G\}$. We see that the following diagram commutes
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}
\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=0.25cm]

\Delta\arrow[d, "I_e"] & \cong & G\arrow[d, "\text{Ad}"] \\
\text{GL}(T_e G) & \cong & \text{GL}({\mathfrak g})
     
\end{tikzcd}
\end{document}
```
where $I_e$ is the isotropy representation of $\Delta$ and $\frak g$ is the Lie algebra of $G$. 

**Prop:** Let $G$ be a Lie group and $\frak g$ its Lie algebra. Suppose $g$ is a bi-invariant metric on $G$, and ${\langle\cdot, \cdot\rangle}$ is the corresponding inner product on $\frak g$. We see that $\text{ad}(X)$ is a a skew-adjoint endomorpohism of $\frak g$ for every $X, Y, Z\in \frak g$: $$\langle \text{ad}(X)Y, Z\rangle  = -\langle Y, \text{ad}(X)Z\rangle. $$
**Th:** Let $G$ be a Lie group and $\frak g$ its Lie algebra. Suppose $g$ is a bi-invariant metric on $G$, and $\nabla$ be its [[The Levi-Civita Connection on Riemannian Manifolds|Levi-Civita connection]]. We see that if $X$ and $Y$ are left-invariant vector fields, then $$\nabla_XY  = \frac12[X, Y].$$Additionally, the geodesics of $g$ starting at the identity are exactly the one-paramenter subgroups. We see that the restricted [[The Exponential Map on Riemannian Manifolds|exponential of Riemannian manifolds]] at the identity coincides with the [[The Exponential Map on Lie Groups|Lie group exponential]] $\exp^G:\mathfrak g\to G$.

$(*)$ **Th (Milnor):** The only Lie groups that admit bi-invariant metrics are those that are isomorphic to direct products of compact groups and abelian groups. 