---
tags:
  - Topology
aliases:
---
Subjects: [[Topology]]
Links: [[Compactness]], [[Hausdorff Spaces]], [[Baire's Category Theorem]], [[Relative Compactness]], [[Topological Manifolds]], [[σ-Compactness]]

**Def:** A topological space $X$ is said to be *locally compact* if for every $p\in X$ there is a compact subset of $X$ containing a neighbourhood of $p$. 

**Prop:** Let $X$ be a $T_2$ space. The following are equivalent.
- $X$ is locally compact.
- Each point of $X$ has a precompact neighbourhood.
- $X$ has a basis of precompact open subsets. 

**Cor:** Let $X$ be a locally compact Hausdorff space, let $K$ be a compact subset of $X$, and let $U$ be an open subset of $X$ such that $K \subseteq U$. Then there is an open subset $V$ of $X$ that has a compact closure and satisfies $K \subseteq V \subseteq \overline V \subseteq U$. 

**Prop:** Every manifold with or without boundary is locally compact. 

**Prop:** Let $X$ be a locally compact Hausdorff space, then it is [[Tychonoff spaces|Tychonoff]].

**Prop:** Any open or closed subset of a locally compact $T_2$ space is locally compact $T_2$ space.

**Cor:** Let $X$ be a locally compact Hausdorff space, and let $Y$ be a subspace of $X$. If $Y$ is locally compact iff $Y = U \cap F$ for some open subset $U$ and some closed subset $F$ of $X$. 

**Prop:** Let $X$ be a second countable locally compact Hausdorff space. Then each open subset of $X$ is $F_\sigma$ and is in fact the union of a sequence of compact sets. In particular, $X$ is [[Perfect Spaces|perfect]]. 

**Cor:** Every second countable locally compact Hausdorff space is $\sigma$[[σ-Compactness|-compact]]

**Baire Category Theorem:** Every locally compact $T_2$ space is a Baire space

**Lemma:** Suppose $q:X \to Y$ is a quotient map and $K$ is a locally compact $T_2$ space. Then the product map $q\times \text{id}_K: X \times K \to Y \times K$ is a quotient map.

**Prop:** A second countable, locally compact Hausdorff space admits an exhaustion by compact sets. 

**Prop:** A second countable, locally compact $T_2$ space is $\sigma$[[σ-Local Compactness|-locally compact]]. 

**Paracompactness Theorem:** Every second countable, locally compact Hausdorff space is [[Paracompacteness|paracompact]].

**Cor:** Every topological manifold is paracompact.

**Lemma:** Let $X$ be a locally compact Hausdorff space. If $X$ is second countable, then its one-point compactification is also second countable. 

**Th:** Every second countable, locally compact Hausdorff space is [[Metrizable Spaces|metrisable]].

**Prop:** The finite product of locally compact spaces is locally compact. 