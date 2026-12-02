---
tags:
  - GroupTheory
---
Subjects: [[Group Theory]]
Links: [[Linear Actions]], [[Group Homomorphisms and Isomorphisms]], [[General Linear Group]]

**Def:** If $G$ is a group, and $V$ is a $K$-vector space, a *linear representation* of $G$ in $V$ is a homomorphism $$\varphi: G\to\text{GL}(V).$$
We are going to focus in particular to finite dimensional complex vector spaces.

**Def:** The dimension of the $\Bbb C$-vector space $V$ is called the *degree* of the representation ${\varphi: G\to\text{GL}(V)}$ and we call $V$ the representation space.

If $\dim V = n$, then we know that there's an isomorphism $\text{GL}(V) \cong \text{GL}(n, \Bbb C)$. For this reason, for a representation ${\varphi: G\to\text{GL}(V)}$, we can think of it as ${\varphi: G\to\text{GL}(n, \Bbb C)}$ as the same representation, that associates each element of $g\in G$ to a invertible matrix $\varphi(g)\in \text{GL}(n, \Bbb C)$. 

**Def:** Let $G$ be a group, and $\varphi: G \to \text{GL}(V)$ and $\phi: G\to\text{GL}(W)$ be representations of $G$. We say that they are *equivalent* or *isomorphic*, if there's a linear isomorphism $f: V \to W$ such that for all $s\in G$, it is satisfied $$ f\circ \varphi(s) = \phi(s) \circ f,$$in other words, the following diagram commutes for every $s\in G$:
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     V\arrow[r, "f"]\arrow[d, "\varphi(s)"] & W\arrow[d, "\phi(s)"] \\
     V\arrow[r, "f"] & W
\end{tikzcd}
\end{document}
```


**Example:**
- If $G$ is a group and we define $\varphi: G\to \Bbb C^\times$ by $\varphi(g) = 1$ for every $g\in G$, it is a rank $1$ representation and it is called the *trivial representation.*
- If $C_n$ is a finite cyclic group of order $n$, the representation $\varphi: C_n \to \Bbb C^\times$ is a representaion of rank $1$, and $\mu_n\subseteq \Bbb C^\times$ is the set $n$th roots of unity. Because $C_n$ is cyclic, then its representation is detemined by its value at a generator. Let $g\in C_n$ be a fixed generator, then for each root $\omega\in\mu_n$, we can define $\varphi_\omega: C_n \to \Bbb C^\times$ by $\varphi_\omega(g) := \omega$. 
- We see that $\text{sgn}:S_n \to \{\pm 1\}$ is a representation of rank $1$.

**Def:** Let $G$ be a finite group of order $n$, and let $V$ be an $n$ dimensional $\Bbb C$-vector space with base $\beta := \{v_g\}_{g\in G}$ indexed by the elements of the group. For each $\sigma\in G$, we define ${\rho(\sigma): \beta\to \beta}$ by $\rho(\sigma)(v_g) = v_{\sigma g}$, which is a bijection. Then, by the universal property of bases, we can extend to a linear function $\rho(\sigma): V\to V$. The representation $\rho: G\to \text{GL}(V)$ is called the *regular representation* of $G$, and by definition it has rank equal to the order of $G$.

