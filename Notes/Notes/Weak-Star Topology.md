---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Locally Convex Topological Vector Spaces]], [[Topological Dual Vector Space]], [[Weak Topology on Normed Spaces]], [[Separation of Convex Sets in Topological Vector Spaces]]

**Def:** Let $X$ be a normed vector space and let $X^*$ be its dual space. The *weak$^*$ topology* on $X^*$ is $\sigma(X^*, \iota[X])$, where $\iota: X\to X^{**}$ is the canonical embedding from $X$ to its bidual. Since $\iota[X]$ has exactly the same information as $X$, since it is an embedding we use a slight abuse in notation. We the weak$^*$ topology to be $\sigma(X^*, X)$. We see that $(X^*, \sigma(X^*, X))$ is a locally convex Hausdorff topological vector space.

Let us note the following relations between the strong, weak and weak$^*$ topologies on $X^*$ $$\sigma(X^*, X) \subseteq \sigma(X^*, X^{**}) \subseteq \tau(X^*, \|\cdot \|_{X^*}). $$It is clear that these weak and weak$^*$ topologies agree when $X$ is a [[Reflexive Banach Spaces|reflexive]] Banach space.

**Def:** Let $(x_n)_{n<\omega}$ be a sequence in $X$ and let $x\in X$. Then we know that $x_n$ *converges weakly* to $x$, i.e. in the weak topology, iff $$\langle x^*, x\rangle  = \lim_{n\to\infty} \langle x^*, x_n\rangle \qquad \text{for all }x^*\in X^*.$$In this case we have a couple of notations: $x_n \rightharpoonup x$,  $x_n \xrightharpoonup{\quad} x$, $x_n \stackrel{w}{\to} x$, $x_n \xrightarrow{\sigma(X, X^*)} x$, $x_n \overset{w}{\longrightarrow} x,$ $x_n \xrightharpoonup{w} x$, or $x = \text{w}-\lim_{n\to\infty}x_n$. 

**Def:** Let $(x_n^*)_{n<\omega}$ be a sequence in $X^*$. Then we know that $x_n^*$ *converges weakly$^*$* to $x$, i.e. in the weak$^*$ topology, iff $$\langle x^*, x\rangle  = \lim_{n\to\infty} \langle x^*_n, x\rangle \qquad \text{for all }x\in X.$$In this case we have a couple of notations: $x_n^* \xrightharpoonup{*} x^*$,  $x_n^* \xrightharpoonup{w^*} x^*$, $x_n^*\xrightarrow{\sigma(X^*, X)} x^*$, $x_n^* \overset{w^*}{\longrightarrow} x^*$, or $x^* = \text{w}^*-\lim_{n\to\infty}x_n^*$. 

**Prop:** Let $X$ be a normed vector space. The canonical inclusion $\iota: (X, \sigma(X, X^*))\to (X^{**}, \sigma(X^{**}, X^*))$ is continuous, meaning $\iota$ is continuous with respect to the weak topology on $X$ and the weak$^*$ topology.

**Th:** Let $X$ be a normed vector space and let $\Lambda:X^*\to\Bbb F$ be a linear functional on its dual space. Then the following are equivalent. 
- $\Lambda$ is continuous with respect to the weak$^*$ topology on $X^*$.
- The kernel of $\Lambda$ is a weak$^*$ closed linear subspace of $X^*$.
- $\Lambda$ belongs to the image of the inclusion $\iota:X \to X^{**}$, i.e, there exists an element $x\in X$ such that $\Lambda(x^*) = \langle x^*, x\rangle$ for all $x^*\in X^*$. 

**Cor:** Let $X$ be normed vector space and let $E\subseteq X^*$ be a linear subspace of its dual. Then the following hold.
- The linear subspace $^\bot(E^\bot)$ is the weak$^*$ closure of $E$.
- $E$ is weak$^*$ closed iff $^\bot(E^\bot) =E$.
- $E$ is weak$^*$ dense in $X^*$ iff $^\bot E = \{0\}$. 

**Cor:** Let $X$ be a real normed vector space and let $A, B\subseteq X^*$ be a nonempty disjoint convex sets such that $A$ is weak$^*$ open. Then there exists an element $x\in X$ such that $$\langle x^*, x\rangle > \sup_{y^*\in B}\langle y^*, x\rangle \qquad \text{for all }x^* \in A.$$
**Cor:** Let $X$ be an infinite-dimensional real normed vector space and define $$S^* := \{x^*\in X^*\mid \|x^*\| = 1\},\qquad B^* := \{x^*\in X^*\mid \|x^*\| \le 1\}. $$Then $B^*$ is the weak$^*$ closure of $S^*$.

**Goldstine's Theorem:** Let $X$ be a normed vector space and let $\iota:X \to X^{**}$ be the natural inclusion. Then the following hold.
- $\iota[X]$ is weak$^*$ dense in $X^{**}$.
- Assume $X$ is infinite-dimensional and denote by $S\subseteq X$ the closed unit sphere. Then the weak$^*$ closure of $\iota[S]$ is the closed unit ball $B^{**}\subseteq X^{**}$. 

**Theorem (Bounded Weak$^*$ Metrizability):** Let $X$ be a separable normed vector. If $K \subseteq X^*$ is a bounded subset, then the relative weak$^*$ topology $\sigma(X^*, X)\vert{}_K$ is metrizable. In particular, if $\{x_k\}_{k=1}^\infty$ is a countable dense subset of $X \setminus \{0\}$, a metric inducing the relative weak$^*$ topology on $K$ is given by: $$d(x^*, y^*) = \sum_{k=1}^\infty \frac{1}{2^k} \frac{\vert{}\langle x^* - y^*, x_k \rangle\vert{}}{\Vert{}x_k\Vert{}} \qquad \text{for } x^*, y^* \in K.$$