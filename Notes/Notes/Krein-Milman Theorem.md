---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Convex Hulls]], [[Locally Convex Topological Vector Spaces]]

**Def:** Let $X$ be a real vector space and let $K\subseteq X$ be a nonempty convex subset. A subset $F\subseteq K$ is called a *face of $K$* if $F$ is a nonempty convex subset of $K$ and  $x_0, x_1\in K$, $0<\lambda<1$, and $$(1-\lambda)x_0+\lambda x_1\in F,$$ then $x_0, x_1\in F$. An element $x\in K$ is called an *extremal point of $K$* if $x_0, x_1\in K$, $0<\lambda<1$, and $(1-\lambda)x_0+\lambda x_1= x$, then $$x_0 = x_1 = x.$$This means that the singleton $\{x\}$ is a face of $K$, or equivalently, that there is no open line segment in $K$ that contains $x$.  Denote the set of extremal points of $K$ by $$\text{Ext}(K) = \mathcal E(K) := \{x\in K \mid x\text{ is an extremal point}\}. $$
Recall that the convex hull of a set $A\subseteq X$ is denoted by $\text{conv}(A)$ and the its closure, the closed convex hull of $E$, is denoted by $\overline{\text{conv}}(A)$ whenever $X$ is a topological vector space.

**Krein-Milman Theorem:** Let $X$ be a locally convex Hausdorff topological vector space and let $K\subseteq X$ be a nonempty compact convex set. Then $K$ is the closed convex hull of its extremal points, i.e., $K = \overline{\text{conv}}(\text{Ext}(K))$. In particular, $K$ admits an extremal point, i.e., $\text{Ext}(K) \neq \varnothing$.

