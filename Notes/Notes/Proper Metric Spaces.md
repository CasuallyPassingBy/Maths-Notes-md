---
tags:
  - Analysis
---
Subjects: [[Metric and Normed Spaces]]
Links: [[Compactness in Metric Spaces]], [[Metric Spaces]], [[Topology of Metric Spaces]], [[Complete Metric Spaces]]

**Def:** A metric space $(M,d)$ is *proper* if every closed bounded subset of $M$ is compact. If $(M, d)$ is proper we can also say that $(M, d)$ have the *Heine-Borel property*

Completeness is a strict requirement: if $(M, d)$ is not complete, there is a Cauchy sequence $(x_n)$ that fails to converge. Any Cauchy sequence is bounded, and because $(x_n)$ does not converge, it has no convergent subsequence, so the closure of $\{x_n : n \ge 1\}$ is closed and bounded without being compact.

Completeness alone is not sufficient: any infinite-dimensional Banach space fails to have the Heine–Borel property (for instance, its closed unit ball is closed and bounded but not compact; see [[Compactness in Metric Spaces#Riesz Theorem|Riesz's theorem]]). This shows that an additional condition, such as [[Local Compactness|local compactness,]] is needed.

**Obs:** If $(M, d)$ is proper, then $(M, d)$ is complete and locally compact. 

**Th:** Let $(M, d)$ be a metric space. The following statements are equivalent.
- $(M, d)$ is proper.
- Every closed bounded subset is complete and totally bounded. 
- Every closed ball in $M$ is compact. 