---
tags:
  - FunctionalAnalysis
aliases:
  - Banach-Steinhaus Theorem
---
Subjects: [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Bounded Linear Operators]]

**Zabreĭko's Lemma**: Let $X$ be a Banach space and let $p: X \to\Bbb R$ be a seminorm. Then the following statements are equivalent.
- $p$ is continuous.
- There exists a constant $c> 0$ such that $p(x) \le c\|x\|$ for all $x\in X$.
- The seminorm $p$ is countablt subadditive, i.e. $$p\left(\sum_{i = 1}^\infty x_i\right) \le \sum_{i = 1}^\infty p(x_i) $$for every absolutely convergence series $x = \sum_{i = 1}^\infty x_i$ in $X$. 

**Def:** Let $X$ be a set, let $I$ be a set, and let $\{Y_i\mid i\in I\}$ be a collection of normed vector spaces. A family $\{f_i: X \to Y \mid i \in I \}$ of continuous functions is *pointwise bounded* if $$\sup_{i \in I} \|f_i(x)\|_{Y_i} <\infty \quad \text{for all }x\in X. $$
**Lemma:** Let $X$ be a nonempty complete metric space, let $I$ be any set, and, for each $i\in I$, let $f_i:X \to \Bbb R$ be continuous function. Assume that the family $\{f_i\}_{i\in I}$ is pointwise bounded. Then there exists a point $x_0\in X$ and a $\varepsilon>0$ such that $$\sup_{i \in I} \left(\sup_{x\in B_X(x_0, \varepsilon)}|f_i(x)|\right)<\infty.  $$

**The Uniform Boundedness Principle:** Let $X$ be a Banach space, let $I$ be any set for each $i\in I$, let $Y_i$ be a normed vector space and let $A_i:X \to Y_i$ be a bounded linear operator. Assume that the operator family $\{A_i\}$ is pointwise bounded. Then $\sup_{i \in I}\|A_i\|<\infty.$

**Banach-Steinhaus Theorem:** Let $X$ and $Y$ be Banach spaces and let $A_n: X\to Y$, $n<\omega$, be a sequence of bounded linear operators. The the following are equivalent.
1. The sequence $(A_n x)_{n<\omega}$ converges in $Y$ for every $x\in X$.
2. $\sup_{n<\omega}\|A_n\|<\infty$ and there is a dense subset $D\subseteq X$ such that $(A_nx)_{n<\omega}$ is a Cauchy sequence in $Y$ for every $x\in D$.
3. $\sup_{n<\omega}\|A_n\|<\infty$ and there is a bounded linear operator $A:X \to Y$ such that $A_n$ converges strongly to $A$ and $\|A\| \le \liminf_{n\to \infty}\|A_n\|$.
The equivalence of $1.$ and $2.$ continues to hold when $Y$ is not complete.
The equivalence of $1.$ and $3.$ continues to hold when $X$ is not complete.

**Cor:** Let $X$ be a Banach space and let $Y$ and $Z$ be normed vector spaces. Let $B:X \times Y \to Z$ be a bilinear map. Then the following are equivalent.
- $B$ is *bounded*, i.e., there is a constant $c\ge 0$ such that $$\|B(x, y)\|_Z \le c\|x\|_X \|\|y\|_Y $$for all $x\in X$ and all $y\in Y$.
- $B$ is continuous.
- For every $x\in X$ the linear map $Y\to Z: y\mapsto B(x, y)$ is continuous and, for every $y\in Y$, the linear map $X\to Z: x\mapsto B(x, y)$ is continuous.

**Cor:** Let $(T_n)$ be a sequence of bounded linear operators from a Banach space $X$ into a normed space $Y$ such that $\lim T_n X$ exists for each $x\in X$. Define $T: X \to Y$ by the formula $Tx := \lim T_n x$. Then $T$ is a bounded linear operator from $X$ into $Y$.
