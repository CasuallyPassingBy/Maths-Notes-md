---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Locally Convex Topological Vector Spaces]], [[Topological Dual Vector Space]], [[Weak-Star Topology]]

**Def:** Let $X$ be a normed vector space. The *weak topology* on $X$ is the weakest topology with respect to which every bounded linear functional $\varphi:X \to\Bbb R$ is continuous. It is the special case of the topology $\sigma(X, \mathcal F)$ where $\mathcal F = X^*$ is the dual space. We see that $(X, \sigma(X, X^*))$ is a locally convex Hausdorff topological vector space. 

Let us note that every bounded linear functional is continuous with respect to the strong topology $\tau(X, \|\cdot\|)$. Hence $$\sigma(X, X^*) \subseteq \tau(X, \|\cdot\|). $$The weak and strong topologies agree when $X$ is finite-dimensional. 

**Def:** Let $(x_n)_{n<\omega}$ be a sequence in $X$ and let $x\in X$. Then we know that $x_n$ *converges weakly* to $x$, i.e. in the weak topology, iff $$\langle x^*, x\rangle  = \lim_{n\to\infty} \langle x^*, x_n\rangle \qquad \text{for all }x^*\in X^*.$$In this case we have a couple of notations: $x_n \rightharpoonup x$,  $x_n \xrightharpoonup{\quad} x$, $x_n \stackrel{w}{\to} x$, $x_n \xrightarrow{\sigma(X, X^*)} x$, $x_n \overset{w}{\longrightarrow} x,$ $x_n \xrightharpoonup{w} x$, or $x = \text{w}-\lim_{n\to\infty}x_n$. 

**Lemma:** Let $X$ be a normed vector space and let $K\subseteq X$ be a convex subset. Then $K$ is strongly closed iff it is weakly closed.

**Lemma:** Let $X$ be a normed vector space and let $\Lambda:X \to\Bbb F$ be a linear functional. Then $\Lambda$ is continuous with respect to the norm/strong topology on $X$ iff it is continuous with respect to the weak topology. 

**Cor:** Let $X$ be a normed vector space and let $E\subseteq X$ be a linear subspace. Then the following hold. 
- The closure of $E$ is the subspace $\overline E = \,^\bot(E^\bot)$ and agrees with the weak closure of $E$.
- $E$ is closed iff $E$ is weakly closed iff $^\bot(E^\bot) =E$.
- $E$ is dense iff $E$ is weakly dense iff $E^\bot = \{0\}$. 

**Lemma (Mazur):** Let $X$ be a normed vector space and let $x_i\in X$ be a sequence that converges weakly to $x$. Then $$x\in \overline{\text{conv}}(\set{x_i \mid i <\omega}),$$i.e. for every $\varepsilon > 0$ there exist an $n<\omega$ and real numbers $\lambda_1, \dots,\lambda_n$ such that $\lambda_i\ge 0$ for all $i$, $\sum_{i = 1}^n \lambda_i = 1$, and $\|x- \sum_{i =1}^n \lambda_i x_i \| <\varepsilon$. 

**Lemma:** Let $X$ be an infinite-dimensional normed vector space and define  $$S:= \{x\in X\mid \|x\|= 1\}, \quad B := \{x\in X\mid \|x\|\le 1\}. $$Then $B$ is the weak closure of $S$.

**Schur's Theorem:** Let $x_n = (x_{n, m})_{m<\omega}$ for $n<\omega$ be a sequence in $\ell^1$ that converges weakly to an element $x = (x_m)_{m<\omega}\in\ell^1$. Then $x_n \to x$ strongly, i.e. that $\lim_{n\to\infty} \|x_n-x\|_{\ell^1} = 0$. We see that the sequence in $\ell^1$ converges weakly iff it converges strongly. 

This means that the natural question whether every element of $B$ is the limit of a weakly convergent sequence in $S$ has a negative answer in general.

**Theorem (Bounded Weak Metrizability):** Let $X$ be a normed vector space with $X^*$ separable. If $K \subseteq X$ is a bounded subset, then the relative weak topology $\sigma(X, X^*)\vert{}_K$ is metrizable. In particular, a metric inducing the relative weak topology on $K$ is given by:

$$d(x, y) = \sum_{k=1}^\infty \frac{1}{2^k} \frac{\vert{}\langle x_k^*, x - y \rangle\vert{}}{\Vert{}x_k^*\Vert{}}$$

where $\{x_k^*\}_{k=1}^\infty$ is a countable dense subset of $X^* \setminus \{0\}$.

**Cor:** Let $X$ be a Banach space and suppose that $X^*$ is separable. Let $S\subseteq X$ be a bounded set and let $x\in X$ be an element in the weak closure of $S$. Then there is a sequence $(x_n)_{n<\omega}$ in $S$ that converges weakly to $x$. 

**Prop:** Let $X$ be a normed vector space. The canonical inclusion $\iota: (X, \sigma(X, X^*))\to (X^{**}, \sigma(X^{**}, X^*))$ is continuous, meaning $\iota$ is continuous with respect to the weak topology on $X$ and the weak$^*$ topology.

$(*)$**James' Theorem:** Let $C\subseteq X$ be a nonempty bounded weakly closed subset of a Banach space over the reals. Then $C$ is weakly compact iff if for every bounded linear functional on $X$ attains its maximum over $C$. 