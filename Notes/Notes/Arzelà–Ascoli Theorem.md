---
tags:
  - Analysis
---
Subjects: [[Metric and Normed Spaces]]
Links: [[Space of Continuous Functions From Rn to Rm]], [[Compact Sets in Rn]], [[Compactness in Metric Spaces]], [[Complete Metric Spaces]], [[Space of Continuous Functions]], [[Total Boundedness]], [[Relative Compactness in Metric Spaces]], [[Compactness]]

For the rest of this section, let $K=(K, d_K)$ be a compact metric space and $(X, d_X)$ be a metric space, then we will consider the space of continuous functions $$ {\cal C}(K, X) = \{f:K \to X\mid f \text{ is continuous} \} $$
Let $\mathcal F\subseteq \mathcal C(K, X)$ is called *pointwise compact* if for every elements $x\in K$, the set $$\mathcal F(x) := \{f(x) \mid f\in \mathcal F\} $$is a compact subset of $X$. It is called *pointwise precompact* if, for every element $x\in X$, the set $\mathcal F(x)$ has a compact closure in $Y$.

**Arzelà–Ascoli Theorem:** Let $K$ be a compact metric space, let $X$ be a metric space, and let $\mathcal F\subseteq \mathcal C(K, X)$. Then the following are equivalent.$
- $\cal F$ is precompact.
- $\cal F$ is pointwise precompact and [[Equicontinuity|equicontinuous]].

Let $X$ and $K$ be compact metric spaces, then a subset ${\cal H}$ of ${\cal C}(K, X)$ is precompact iff ${\cal H}$ is equicontinuous.

**Arzelà–Ascoli Theorem:** Let $K$ be a compact metric space, let $X$ be a metric space, and let $\mathcal F\subseteq \mathcal C(K, X)$. Then the following are equivalent.
- $\cal F$ is compact.
- $\cal F$ is closed, pointwise compact, and equicontinuous.
- $\cal F$ is closed, pointwise precompact, and equicontinuous.

Let $K$ be compact metric space, and $X$ be a complete metric space, the sequence $(f_k)$ in the space ${\cal C}(K, X)$ converges pointwise to the function $f:K \to X$. If ${\cal H}:=\{ f_k \mid k \in \Bbb N\}$ is equicontinuous then $f$ is continuous and $f_k$ converges uniformly to $f$ or $f_k$ converges in ${\cal C}(K,X)$. 

**Arzelà–Ascoli Theorem to $\Bbb R^n$:** Let $K$ be a compact metric space and let $\mathcal F \subseteq \mathcal C(K, \Bbb R^n)$. Then the following hold.
- $\cal F$ is precompact iff it is bounded and equicontinuous.
- $\cal F$ is compact if it is closed, bounded and equicontinuous.

**Arzelà–Ascoli Theorem from $\Bbb R^m$ to $\Bbb R^n$:** Let $A \subseteq \Bbb{R}^m$ be compact and let $B \subseteq \mathcal C(A, \Bbb{R}^n)$. If $B$ is bounded and equicontinuous, then any sequence in $B$ has a uniformly convergent subsequence.

Thus we have a characterization of sequential compactness in $\mathcal C(A, \Bbb{R}^n)$, when $A$ is compact.