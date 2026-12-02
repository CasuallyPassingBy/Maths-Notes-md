---
tags:
  - GroupTheory
---
Subjects: [[Group Theory]]
Links: [[Group Actions]], [[General Linear Group]], [[Vector Spaces]], [[Group Homomorphisms and Isomorphisms]], [[Linear Representation of Finite Groups]]

There's a natural action of $\text{GL}(V)$ on $V$. Let $T\in \text{GL}(V)$ and $v\in V$, we define the action via  ${T\cdot v := Tv}$. Additionally, given a finite ordered base $\beta$, we see that $A\cdot v := T_A v$, where ${A\in \text{GL}(n, F)}$, and $T_A$ is the corresponding linear transformation. Furthermore, we see that this action is *compatible* with the structure of $V$. In particular, if $v, w\in V$, $\lambda\in F$, and $A\in \text{GL}(n, F)$:
- $A \cdot (v+w) = A \cdot v + A\cdot w$, and
- $A\cdot (\lambda v) = \lambda A\cdot v$. 

**Def:** Let $G$ be any group and and has an action on of $G$ on a finite dimensional $K$-vector space $V$, meaning, there's a function $$\cdot : G\times V \to V $$that satisfies the following:
- $e\cdot v =v$ for all $v\in V$.
- $(\sigma\tau)\cdot v = \sigma\cdot (\tau \cdot v)$ for all $\sigma, \tau\in G$ and $v\in V$.
Furthermore, we seay that it is *compatible* with the operations of the vector space $V$, meaning
- $\sigma\cdot (v+w) = \sigma \cdot v + \sigma \cdot w$ for all $\sigma\in G$ and $v, w\in V$.
- $\sigma \cdot (\lambda v) = \lambda (\sigma\cdot v)$ for all $\lambda\in K$, $v\in C$ and $\sigma \in G$.
When this happens, we say tha the action is $G$-*linear* and $V$ is a $G$*-vector space.*

**Th:** There's a bijective correspondence between the set of linear actions of $G$ on a $K$-vector space $V$ and the set $\text{Hom}(G, \text{GL}(V))$.