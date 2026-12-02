---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Bounded Linear Operators]], [[Bounded Multilinear Transformations]], [[Hanh-Banach Theorem and Convex Separation]], [[Tensor Product of Modules]]

**Def:** Let $X$ and $Y$ be real normed spaces. Associated to every pair $(x, y) \in X\times Y$ is a linear functional $$x\otimes y\in \mathcal B(X, Y; \Bbb R)^*$$defined by $\langle x\otimes y, B\rangle := B(x, y)$ for $B\in \mathcal B(X, Y; \Bbb R)$. 

It satisfies $$\|x\otimes y\| = \|x\|_X \|y\|_Y. $$
**Def:** Let $X\otimes Y\subseteq \mathcal B(X, Y;\Bbb R)$ be the smallest closed subspace containing the image of the bilinear map $X \times Y\to \mathcal B(X, Y; \Bbb R)^*: (x, y) \mapsto x\otimes y$. 

**Prop:** For every normed vector space $Z$, the map  $$\mathcal B(X\otimes Y, Z) \to \mathcal B(X, Y; Z): A \mapsto B_A$$defined by $B_A(x, y) := A(x \otimes y)$ for $x, y\in x$ and $A\in \mathcal B(X\otimes Y; Z)$ is an isometric isomorphism. 