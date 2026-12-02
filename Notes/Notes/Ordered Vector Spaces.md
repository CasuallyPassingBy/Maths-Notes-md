---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Hanh-Banach Theorem and Convex Separation]], [[Normed Vector Spaces]], [[Orderings]], [[Ordered Fields]]

**Def:** An *ordered vector space* is a pair $(X, \preceq)$, where $X$ is a real vector space and $\preceq$ is a partial order on $X$ that satisfies the following two axioms for all $x, y, z\in X$ and all $\lambda\in \Bbb R$.
- If $0\preceq x$ and $0\le \lambda$, then $0 \preceq \lambda x$.
- If $x\preceq y$ and $x+z\preceq y+z$. 
In this situation the set $P:= \{x\in X \mid 0\preceq x\}$ is called the *positive cone.* A linear functional $\Phi:X \to \Bbb R$ is called *positive* if $\Phi(x) \ge 0$ for all $x\in P$. 

**Hanh-Banach for Positive Linear Functionals:** Let $(X, \preceq)$ be an ordered vector space and let $P\subseteq X$ be the positive cone. Let $Y\subseteq X$ be a linear subspace satisfies
- For each $x\in X$ there exists a $y\in Y$ such that $x\preceq y$.
Let $\phi:Y \to \Bbb R$ be a positive linear functional, i.e. $\phi(y)\ge 0$ for all $y\in Y \cap P$. Then there exists a positive linear functional $\Phi:X \to\Bbb R$ such that $\Phi|_Y= \phi$. 