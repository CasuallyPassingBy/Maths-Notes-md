---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Hanh-Banach Theorem and Convex Separation]]

Let $\ell^\infty$ be the Banach space of bounded real numbers with the supremum norm and define the shift operator $T: \ell^\infty\to\ell^\infty$ by $$Tx := (x_{n+1})_{n<\omega}\qquad  \text{ for }x = (x_n)_{n<\omega}\in\ell^\infty. $$We consider the subspace $$Y: = \text{Im}(\text{id}_{\ell^\infty} - T) = \{x-Tx \mid x\in \ell^\infty\}. $$
**Lemma:** The subspace $c_0\subseteq \ell^\infty$ of all sequence that converge to zero is contained in the closure of $Y$.

**Lemma:** Let $\Bbb 1 = (1, 1,\dots)\in \ell^\infty$ be the constant sequence with entries $1$. We see that $\sup_{n<\omega} |1+x_{n+1}-x_n| \ge 1$ for all $x\in \ell^\infty$ and, it is easy to see that $$d(\Bbb 1, Y) = 1. $$
**Prop:** There exists a bounded linear functional $\Lambda: \ell^\infty\to\Bbb R$ such that $$\Lambda(\Bbb 1) = 1, \qquad \|\Lambda(\Bbb 1) \| =1, \qquad \Lambda(x-Tx) = 0 \quad \text{for all }x\in \ell^\infty. $$Then it also has the following properties:
- $\Lambda(Tx) = \Lambda(x)$ for all $x\in \ell^\infty$.
- If $x\in \ell^\infty$ satisfies $x_n\ge 0$ for all $n<\omega$, then $\Lambda(x) \ge 0$.
- $\liminf_{n\to\infty} x_n \le \Lambda(x) \le \limsup_{n\to\infty} x_n$ for all $x_n\in\ell^\infty$.
- If $x\in \ell^\infty$ converges, then $\Lambda(x) = \lim_{n\to\infty} x_n$. 

We also notice that $\Lambda(((-1)^n)_{n<\omega}) = 0$, and that $\Lambda(xy) \neq \Lambda(x) \Lambda(y)$ in general for $x, y\in \ell^\infty$. Lastly, there doesn't exist a $y\in \ell^1$ such that $\Lambda(x) = \sum_{n<\omega} x_ny_n$ for all $x\in \ell^\infty$. 