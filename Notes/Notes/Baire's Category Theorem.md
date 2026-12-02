---
tags:
  - Topology
---
Subject: [[Topology]]
Links : [[Special Sets in Topological Spaces]], [[Perfect Spaces]], [[Product Topology]], [[Borel Sets]]

## First and Second Category Subspaces

A subspace $Y$ of $X$ is of *first category*, also called meagre, if it is the union of a countable family of nowhere dense subsets of $X$. When the subspace $Y$ is not of first category on $X$, we call it that is of *second category* on $X$. 

A topological space $X$ is of the first/second category in itself if is first/second category on $X$. 

We see that any subset of a first category space is also of first category, and the countable union of first category sets is also of first category.

Any countable set on a dense-in-itself space where every set with only one point is closed, is of the first category.

Let us note, that the boundary of a closed set is nowhere dense in the space. A subset of a topological space is nowhere dense in that space iff it is a subset of the boundary of a closed set.

A subset $A$ of a topological space $X$ is *nearly open*, *almost open*, and is said to have the *property of Baire* or *Baire property* if there are subsets $M_1$ and $M_2$ of the first category of $X$ such that $(A \setminus M_1) \cup M_2$ is open. 

**Prop:** Let $X$ be a topological space. A subset $A\subseteq X$ is nearly open iff there is an open subset $U\subseteq X$ such that $A\; \triangle\; U$ is a meagre subset. 

**Prop:** Every Borel set of a topological space $X$ is nearly open. 

We have that a space $X$ is of second category in itself, iff for every sequence $\{U_n \mid n \in \Bbb N\}$ of open and dense subsets of $X$, we have that $\bigcap \{U_n \mid n \in \Bbb N\}\ne \varnothing$ 

We say that a topological space $X$ is a *Baire space* if for every sequence of open and dense sets $\{U_n \mid n \in \Bbb N\}$ , we have that $\bigcap \{U_n \mid n \in \Bbb N\}$ is dense in $X$.

**Prop:** In a Baire space, every meagre subset has dense complement. 

**Def:** A subset $A\subseteq X$ is called *residual* if its complement is meagre.

**Lemma:** Let $X$ be a metric space. Then the following hold.
- A subset $A\subseteq X$ is nowhere dense iff its complement $X\setminus A$ contains a dense open subset of $X$.
- If $B\subseteq X$ is meagre and $A\subseteq B$, then $A$ is meagre.
- If $A\subseteq X$ is nonmeagre and $A\subseteq B\subseteq X$, then $B$ is nonmeagre.
- Every countable union of meagre sets is again meagre.
- Every countable intersection of residual sets is again residual.
- A subset of $X$ is residual iff it contains a countable intersection of dense subsets of $X$.

**Lemma:** Let $X$ be a metric space. The following are equivalent.
- Every residual subset of $X$ is dense.
- If $U$ is a nonemepty subset of $X$, then $U$ is nonmeagre.
- If $A_i \subseteq X$ is a sequence of closed sets with empty enterior, then their union has empty interior.
- If $U_i$ is a sequence of dense open sets, then their intersection is dense in $X$.

# Baire's Category Theorem for Metric Spaces
Let $X$ be a nonempty complete metric space. Then the following hold.
- Every residual subset of $X$ is dense.
- If $U$ is a nonempty open set, then $U$ is nonmeagre.
- If $A_i\subseteq X$ is a sequence of closed sets with empty interior, then their union has empty interior.
- If $U_i \subseteq X$ is a sequence of open dense sets, then their intersection is dense in $X$.
- Every residual subset of $X$ is nonmeagre.

Every Baire space is of the second category

Every complete metric space is a Baire space

Every complete metric space is of the second category

Let $X$ be a Baire space iff for every countable family of dense sets $\{G_n \mid n \in \Bbb N\}$ that are $G_\delta$ on $X$, we have that $\bigcap \{G_n \mid n \in \Bbb N\}$ is a dense subset of $X$.


# Locally Compact $T_2$ spaces

Every locally compact $T_2$ space is Baire space.

## Consequences in $\Bbb R$ 

We have that the set $\Bbb Q$ is not a $G_\delta$ subset on the metric of $\Bbb R$

**Th:** Let $$D_+ := \{f\in \mathcal C[0, 1] \mid \exists x \in [0, 1) (|\partial_+f(x)| < \infty)\}.$$Then $D_+$ is of first category in $\mathcal C[0, 1]$.

**Cor:** Let $D := \{f\in \mathcal C[0,1] \mid \exists x\in (0, 1) (|f'(x)| <\infty)\}$. Then $D$ is of first category.

**Cor:** The collection of all members of $\mathcal C[0, 1]$ that are not differentiable anywhere on $(0, 1)$ is of the second category in $\mathcal C[0, 1]$.

**Th:** No Banach space has a countably infinite vector space basis. 

