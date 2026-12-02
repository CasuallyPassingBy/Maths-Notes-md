---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Bases and Dimension]], [[Geometry of Operators and the Closed Graph Theorem|Open Mapping Theorem]]

**Def:** Let $X$ be a separable real Banach space. A *Schauder basis* of $X$ is a sequence $(e_n)_{n<\omega}$ in $X$ such that for every $x\in X$, there exists a unique sequence $(x_n)_{n<\omega}\in \Bbb R^\omega$ such that $$\lim_{n\to\infty} \left\|x-\sum_{k = 0}^n x_k e_k\right\| = 0. $$Associated to every Schauder basis $(e_n)_{n<\omega}$ of $X$ is a unique sequence of bounded linear functionals $e_i^*\in X^*$ such that $\langle e_i^*, e_i\rangle = \delta_{ij}$ for all $i, j<\omega$. Thus the sequence $x_i = \langle e_i^*, x\rangle$ is characterized by the condition above. A Schauder basis $(e_n)_{n<\omega}$ is called *normalized* if $\|e_n\| = 1$ for all $n<\omega$. Associated to every Schauder basis $(e_n)_{n<\omega}$ and every $n<\omega$ is  a projection $\Pi_n:X\to X$ via $$\Pi_n(x) := \sum_{k = 0}^n \langle e^*_k, x\rangle e_k \qquad \text{for }x\in X. $$The operator sequence $\Pi_n\in \mathcal B(X)$ is bounded. 

A Schauder basis $(e_n)_{n<\omega}$ is a called *monotone* if $\|\Pi_n\|\le1$ for all $n<\omega$. It is called *shrinking* if $\lim_{n\to\infty}\|\Pi_n^*(x^*) - x^*\|_{X^*} = 0$ for every $x^*\in X^*$ and so the sequence $(e_n^*)_{n<\omega}$ is a Schauder basis of $X^*$. It is called *boundedly complete* if, for every sequence $(x_n)_{n<\omega} \in\Bbb R^\omega$ such that $\sup_{n<\omega} \|\sum_{k = 0}^n x_ke_k\| <\infty$,  the sequence $\sum_{k = 0}^n x_ke_k$ converges to $X$.

**Lemma:** The operators $\Pi_n: X\to X$ are linear and  $$\Pi_n \circ \Pi_m = \Pi_m \circ \Pi_n = \Pi_m $$for all integers $m \le n<\omega$. In particular, they are projections. 

**Lemma:** We define a map $X\to[0,\infty): x\mapsto \||x|\|$ by the formula $$\||x|\| := \sup_{n<\omega} \|\Pi_n(x)\| \qquad \text{for }x\in X.  $$We see that $\|x\| \le \||x|\|$.  

**Prop:** We see that $(X, \||\cdot|\|)$ is a Banach space. 

**Th:** There exists a constant $c> 0$ such that  $$\sup_{n<\omega}\|\Pi_n(x)\| \le c\|x\| \qquad \text{for all }x\in X. $$We can also see that $(X, \|\cdot\|)$ is equivalent to $(X, \||\cdot|\|)$. 

$(*)$ **Th (James):** A Banach space $X$ with a Schauder basis $(e_n)_{n<\omega}$ is reflexive iff the basis is both shrinking and boundedly complete. 

**Def:** A Schauder basis $(e_n)_{n<\omega}$ of a Banach space $X$ is called *unconditional* if the sequence $(e_{\sigma(n)})_{n<\omega}$ is a Schauder basis for every bijection $\sigma: \omega\to\omega$. 

If $X$ is a separable Hilbert space, then its countable orthonormal basis $(e_n)_{n<\omega}$ is a Schauder basis that is always normalized, monotone, unconditional, shrinking, and boundedly complete.
