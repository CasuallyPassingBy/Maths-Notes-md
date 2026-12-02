---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Weak-Star Topology]], [[The Principle of Uniform Boundedness and Banach-Steinhaus|Banach-Steinhaus Theorem]], [[Compactness]], [[Sequential Compactness]]

**Th (Banach-Alaoglu: The Separable Case):** Let $X$ be a separable normed vector space. Then every bounded sequence in the dual space $X^*$ has a weak$^*$ convergence subsequence.

**Th (Banach-Alaoglu: The General Case):** Let $X$ be a normed vector space. Then the closed unit ball $$B^*:= \{x^*\in X^*\mid \|x^*\|\le 1\}  $$in the dual space $X^*$ is weak$^*$ compact.

**Th:** Let $X$ be a separable Banach space and let $K \subseteq X^*$. Then the following are equivalent.
1. $K$ is weak$^*$ compact.
2. $K$ is bounded and weak$^*$ closed.
3. $K$ is *sequentially weak$^*$ compact*, i.e. every sequence in $K$ has a weak$^*$ convergent subsequence with limit in $K$.
4. $K$ is bounded and _sequentially weak$^*$ closed*, i.e., whenever a sequence in $K$ converges weak$^*$ to an element $x^* \in X^*$, we have $x^* \in K$.

The implications $1.\iff 2.$, $2.\implies 4.$ and $3.\implies 4.$ continue to hold when $X$ is not separable. 

**Theorem (Bounded Weak$^*$ Metrizability):** Let $X$ be a separable normed vector. If $K \subseteq X^*$ is a bounded subset, then the relative weak$^*$ topology $\sigma(X^*, X)\vert{}_K$ is metrizable. In particular, if $\{x_k\}_{k=1}^\infty$ is a countable dense subset of $X \setminus \{0\}$, a metric inducing the relative weak$^*$ topology on $K$ is given by: $$d(x^*, y^*) = \sum_{k=1}^\infty \frac{1}{2^k} \frac{\vert{}\langle x^* - y^*, x_k \rangle\vert{}}{\Vert{}x_k\Vert{}} \qquad \text{for } x^*, y^* \in K.$$