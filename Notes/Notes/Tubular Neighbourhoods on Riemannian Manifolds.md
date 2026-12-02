---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Riemannian Metrics on Smooth Manifolds|Riemannian Manifolds]], [[The Whitney Approximation Theorem]], [[The Exponential Map on Riemannian Manifolds]], [[Embedded Smooth Submanifolds]], [[The Normal Bundle of a Riemannian Submanifold]]

**Def:** Suppose $(M, g)$ is a Riemannian manifold, $P\subseteq M$ is an embedded submanifold, and ${\pi: NP\to P}$ is the normal bundle of $P$ in $M$. Let $\mathcal E\subseteq TM$ denote the domain of the exponential map of $M$ and $\mathcal E_P :=\mathcal E\cap NP$. Let $E: \mathcal E_P \to M$ denote the restriction of $\exp$, the exponetial of $M$, to $\mathcal E_p$. We call $E$ the *normal exponential map of $P$ in $M$.*

A *normal neighbourhood of $P$ in $M$* is an open subset $U\subseteq M$ that is the diffeomorphic image under $P$ of an open subset $V\subseteq \mathcal E_P$ whose intersection with each fiber $N_x P$ is [[Normed Vector Spaces#^525c9d|star-shaped]] with respect to $0$. A normal neighbourhood if $P$ in $M$ is called a *tubular neighbourhood* if it is the diffeomorphic image under $E$ of a subset $V\subseteq \mathcal E_P$ of the form $$V = \{(x, v)\in NP\mid \|v\|_g <\delta(x)\}, $$for some positive continuous function $\delta:P\to \Bbb R$. If $U$ is the diffeomorhic image of such a set $V$ for some constant $\delta(x) =\varepsilon$, then it is called a *uniform tubular neighbourhood* of radious $\varepsilon$, or an $\varepsilon$*-tubular neighbourhood*.

**Tubular Neighbourhood Theorem:** Let $(M, g)$ be a Riemannian manifold. Every embedded submanifold of $M$ has a tubular neighbourhood in $M$, and every compact submanifold has a uniform tubular neighbourhood. Aditionally, we can always ask for our $\delta$ to be smooth by [[The Whitney Approximation Theorem|Whitney's approximation theorem]]. 

**Prop:** Suppose $(M, g)$ is a Riemannian manifold and $P\subseteq M$ is an embedded submanifold. Then $P$ has a tubular neighbourhood that is diffeomorphic to the total space of the normal bundle $NP$, by a diffeomorphism that sends the zero section of $NP$ to $P$. 

# Fermi Coordinates

Let $P$ be an embedded $p$-dimensional submanifold of a Riemannian $n$-manifold $(M, g)$, and let $U\subseteq M$ be a normal neighbourhood of $P$, with $U = E[V]$ for some appropiate open subset ${V\subseteq NP}$. 

Let $(W_0,\psi)$ be a smooth coordinate chart for $P$, and let $(E_1,\dots, E_{n-p})$ be a local orthonormal frame for the normal bundle $NP$; by shrinking $W_0$ if necessary, we can assume that the coordinates and the local frame are defined on the same open subset $W_0\subseteq P$. Let ${\widehat W_0 = \psi[W_0]\subseteq\Bbb R^p}$, and let $NP|_{W_0}$ be the portion of the normal bundle over $W_0$. The coordinate map $\psi$ and the frame $(E_j)$ yield a diffeomorphism $B: \widehat W_0\times \Bbb R^{n-p}\to NP|_{W_0}$ defined by $$B(x^1,\dots, x^p,v^1,\dots, v^{n-p}) = (q, v^1E_1|_q+\dots +v^{n-p}E_{n-p}|_q). $$where $q = \psi^{-1}(x^1,\dots, x^p)$. Let $V_0= V \cap NP|_{W_0}\subseteq NP$ and $U_0= E[V_0]\subseteq M$, and define a smooth map $\varphi: U_0\to \Bbb R^n$ by $\varphi =B^-1 \circ (E|_{V_0})^{-1}$:

```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     NP|_{W_0}\arrow[r, "B^{-1}"] & \widehat W_0\times \Bbb R^{n-p}\subseteq\Bbb R^n \\
     U_0.\arrow[u, "(E|_{V_0})^{-1}"]\arrow[ur, "\varphi"]
   \end{tikzcd}
\end{document}
```
The coordinate map can also be written $$\varphi: E(q, v^1E_1|_q+\dots+v^{n-p}E_{n-p}|_q)\mapsto (x^1(q), \dots, x^p(q), v^1, \dots, v^{n-p}). $$Coordinates of this form are called *Fermi coordinates*, after the Italian physicists Enrico Fermi, who first introduced them in the special case in which $P$ is the image of a geodesic in $M$.

**Properties of Fermi Coordinates:** Let $P$ be an embedded $p$-dimensional submanifold of a Riemannian $n$-manifold $(M, g)$, let $U$ be a normal neighbourhood of $P$ in $M$, and let $(x^1,\dots, x^p, v^1, \dots, v^{n-p})$ be Fermi coordinates on an open subset $U_0\subseteq U$. For convenience, we also write $x^{p+j} = v^j$ for $j = 1, \dots, n-p$.
- $P \cap U_0$ is the set of points where $x^{p+1} = \cdots =  x^n = 0$.
- At each point $q\in P\cap U_0$, the metric components satisfy the following $$g_{ij} = g_{ji} = \begin{cases}0, & 1\le i \le p \land p+1\le j \le n, \\\delta_{ij}, & p+1 \le i, j\le n.\end{cases} $$
- For every $q\in P\cap U_0$ and $v =v^1E_1|_q+\dots+v^{n-p}E_{n-p}|_q\in N_q P$, the geodesic $\gamma_v$ starting at $q$ with initial velocity $v$ is the curve with coordinate expression ${\gamma_v(t) = (x^1(q), \dots, x^p(q),tv^1,\dots, tv^{n-p})}$.
- At each $q\in P\cap U_0$, the Christoffel symbols in these coordinates satisfy $\Gamma^k_{ij} = 0,$ provided ${p+1 \le i, j\le n.}$
- At each $q\in P\cap U_0$, the partial derivatives $\partial_i g_{jk}(q)$ vanish for $p+1\le i, j, k\le n.$