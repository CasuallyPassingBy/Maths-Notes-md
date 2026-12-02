---
tags:
  - MeasureTheory
---
Subjects: [[Measure Theory]], [[Functional Analysis]]
Links: [[Weak Topology on the Space of Radon Measures]], [[Measurable Functions]], [[Measures on Hausdorff Spaces]], [[Banach-Alaoglu Theorem]]

**Def:** Let $(X, {\mathscr A})$ be a measurable space and let $f:X \to X$ be a measurable function from $X$ to itself. A measure $\mu$ on $(X, {\mathscr A})$ is said to be *invariant under* $f$ if, for every measurable set $A$ $A\in\mathscr A$, $\mu(f^{-1}[A]) = \mu(A)$. In terms of the pushforward measure, this states that $f_*\mu = \mu$. 

We can also define the collection of measures on $X$ that are invariant under $f$ sometimes denoted as $M_f(X)$. 

Let us note that $M_f(X, {\mathscr A})$ is a a convex set of $M(X, {\mathscr A})$.

**Lemma:** Every homeomorphism of a compact metric space admits an invariant Borel probability measure. 

**Cor:** Let $X$ be a compact metric space and let $\phi:X \to X$ be a homeomorphism. Then the set $P_\phi(X)$ of $\phi$-invariant Borel probability measures on $M$ is a weak$^*$ compact convex subset of $M(X)$,