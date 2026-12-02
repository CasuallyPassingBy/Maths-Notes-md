---
tags:
  - FunctionalAnalysis
---
moSubjects: [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Hanh-Banach Theorem and Convex Separation]], [[Krein-Milman Theorem]]

**Ruston's Theorem:** The following properties of a normed vector space $X$ are equivalent.
- If $x, y\in X$ satisfy $x\neq y$, and $\|x\| = \|y\| = 1$, then $\|x+y\| <2$.
- If $x, y\in X$ satisfy $x\neq 0 \neq y$ and $\|x+y\| = \|x\| + \|y\|$, then $x = \lambda y$ for $\lambda > 0$.
- If $x^*\in X^*$ is a nonzero bounded linear functional then there exists at most one element $x\in X$ such that $\|x \| =1$ and $\langle x^*, x\rangle = \|x^*\|$. 

**Def:** The normed vector space $X$ is called *strictly convex* if it satisfies these equivalent conditions. 

**Prop:** If $X$ is a normed space such that $X^*$ is strictly convex, $Y\subseteq X$ is a linear subspace, and $y^*:Y \to\Bbb R$ is a bounded linear functional, then there is a unique $x^*\in X$ such that $x^*|_Y = y^*$ and $\|x^*\| = \|y^*\|$. 

**Prop:** 

**Prop:** Let $X$ be an infinite-dimensional relfexive Banach space. 