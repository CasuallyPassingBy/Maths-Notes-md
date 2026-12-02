---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Weak-Star Topology]], [[Banach-Alaoglu Theorem]], [[Topological Dual Vector Space]], [[Axiom of Choice#Principle of Dependent Choice|Axiom of Dependent Choice]], [[Hanh-Banach Theorem and Convex Separation]]

**Banach–Dieudonné Theorem:** Let $X$ be a Banach space, let $E\subseteq X^*$ be a linear subspace of $X^*,$ and let $B^* := \{x^*\in X^*\mid \|x^*\|\le 1\}$. Assume that the intersection $E\cap B^*$ is weak$^*$ closed and let $x_0^*\in X^*\setminus E$. Then $$d(x_0^*, E) =\inf_{x^*\in E} \|x_0^*-x^*\|> 0,$$and if, $0<\delta<d(x_0^*, E)$, then there is a vector $x_0\in X$ such that $$\langle x_0^*, x_0\rangle  = 1, \qquad \|x_0\| \le \delta^{-1}. \qquad x_0\in \, ^\bot E  .$$

**Cor:** Let $X$ be a Banach space and let $E\subseteq X^*$ be a linear subspace of its dual space. Then the following are equivalent.
- $E$ is weak$^*$ closed.
- $E\cap B^*$ is weak$^*$ is closed.
- $^\bot(E^\bot) = E$. 

**Banach–Dieudonné-Krein-Šmulian Theorem:** Let $X$ be a Banach space and let $K\subseteq X^*$ be a convex set. If for every $n<\omega$, the set $K\cap nB^*$ is weak$^*$ closed, where $B^* := \{x^*\in X^* \mid \|x^*\|\le 1\}$, then $K$ is weak$^*$ closed. 