---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Banach-Alaoglu Theorem]], [[Weak Topology on Normed Spaces]], [[Hanh-Banach Theorem and Convex Separation]], [[Reflexive Banach Spaces]], [[Compactness]], [[Sequential Compactness]], [[Banach-Dieudonné Theorem]]

**Helly's Theorem:** Let $X$ be a normed vector space and let $x_1^*, \dots, x_n^*\in X^*$ and $c_1, \dots, c_n\in \Bbb F$. Fix a real number $M \ge 0$. Then the following are equivalent.
- For every $\varepsilon> 0$ there exists an $x\in X$ such that  $$\| x\| < M+\varepsilon, \qquad \langle x_i^*, x\rangle = c_i \text{ for }i =1,\dots, n. $$
- Every vector $\lambda = (\lambda_1,\dots, \lambda_n)\in\Bbb F^n$ satisfies the inequality $$\left| \sum_{i = 1}^n \lambda_i c_i \right| \le M \left\| \sum_{i = 1}^n \lambda_i x_i^*\right\|. $$

**Eberlein-Šmulian Theorem:** Let $X$ be a Banach space and let $B := \{x\in X \mid \|x\| \le 1\}$ be the closed unit ball. Then the following are equivalent.
- $X$ is reflexive.
- $B$ is weakly compact, i.e. compact in weak topology,
- $B$ is sequentially weakly compact, i.e. sequentially compact in the weak topology.
- Every bounded sequence in $X$ has a weakly convergent subsequence, i.e. every bounded sequence in $X$ has a convergence subsequence in the weak topology. 