---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Topological Vector Spaces]], [[Hanh-Banach Theorem and Convex Separation]]

**Lemma:** Let $X$ be a topological vector space and let $K\subseteq X$ be a convex subset. Then the closure $\overline K$ and the interior $\text{int}(K)$ are convex subsets of $X$. Moreover, if $\text{int}(K) \neq\varnothing,$ then $K \subseteq \overline{\text{int}(K)}$. 

**Separation of Convex Sets:** Let $X$ be a topological vector space and let $A, B\subseteq X$ be nonempty disjoint convex sets such that $A$ is open. Then there is a continuous linear functional $\Lambda:X \to\Bbb R$ such that $$\Lambda(x) > \sup_{y\in B} \Lambda(y) \qquad \text{for all }x\in A. $$