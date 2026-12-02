---
tags:
  - GroupTheory
---
Subjects: [[Group Theory]]
Links: [[Matrix Groups]], [[General Linear Group]], [[Rings and Fields]], [[Special Linear Group]], [[Real Projective Space]], [[Complex Projective Space]]

**Def:** Let $V$ be a finite dimensional vector space over $K$. We say that a linear transformation $T$ is a *scalar transformtion* if $T = \lambda I$, where $I$ is the identity fucntion, and $\lambda\in K^\times$. The set of scalar transformations on $V$ is denoted by $\text Z(V)$.

**Def:** We say that a matrix $A$ is a scalar $n\times n$ matrix if $A = \lambda I_n$, where $I_n$ is the identity matrix, and $\lambda\in K^\times$. The set of scalar matrices is denoted by $\text Z(n, K)$. 

Let's note that $\text Z(V) \trianglelefteq \text{GL}(V)$. 

**Def:** Let $V$ be a finite dimensional vector space over $K$. We define the *projective linear group* or the *projective general linear group* by $$\text{PGL}(V) := \text{GL}(V)/\text Z(V). $$It is analogous, when we are considering $n\times n$ matrices, $$\text{PGL}(n, K) := \text{GL}(n, K)/\text Z(n, K), $$where $\text Z(n, K)$ as the set of scalar matrices.