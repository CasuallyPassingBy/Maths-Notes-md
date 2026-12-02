---
tags:
  - ProbabilityTheory
  - MeasureTheory
---
Subjects: [[Probability Theory]], [[Measure Theory]]
Links: [[Product of σ-Algebras]], [[Finite Product of Measures]], [[Polish Spaces]]

**Prop:** Let $\{(\Omega_i, {\mathscr A}_i, \Bbb P_i)\}_{i\in I}$ be a family of probability spaces indexed by $I$, let $(\Omega, {\mathscr A})$ be the product of measurable spaces $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I}$ and for each ${i\in I}$ let $X_i$ be the coordinate projection from $\Omega$ to $\Omega_i$. Then there is a unique probability measure $\Bbb P$ on $(\Omega, {\mathscr A})$ such that
- for each ${i\in I}$ the distribution of $X_i$ is $\Bbb P_i$, and
- the random variables $\{X_i\}_{i\in I}$ are independent.

**Kolmogorov Consistency Theorem:** Let $I$ be a set, let $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I}$ be an indexed family of measurable spaces, and let ${\mathscr I} := [I]^{<\omega}\setminus\{\varnothing\}$. We define product measurable spaces $(\Omega, {\mathscr A})$ to be the product of $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I}$ and $(\Omega_{I_0}, {\mathscr A}_{I_0})$ to be the product $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I_0}$, plus projections $X_{I_0}: \Omega\to \Omega_{I_0}$ and $\text{proj}_{I_2, I_1}; \Omega_{I_1} \to\Omega_{I_2}$ where $I_0, I_1, I_2\in \mathscr I$ and $I_2\subseteq I_1$. Let $\set{\Bbb P_{I_0}}_{I_0\in \mathscr I}$ be an indexed family of probability measures on the spaces $\set{(\Omega_{I_0}, {\mathscr A}_{I_0})}_{I_0\in \mathscr I}$. If ^006306
- the measurable spaces $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I}$ are all standard, and
- the measures $\set{\Bbb P_{I_0}}_{I_0\in \mathscr I}$ are consistent, meaning that if $I_1, I_2\in\mathscr I$ and $I_2\subseteq I_2$, then $$\Bbb P_{I_2} = \Bbb P_{I_1} \text{proj}_{I_2, I_1}^{-1},$$
then there is a unique probability measure $\Bbb P$ on $(\Omega, {\mathscr A})$ such that for each $I_0\in \mathscr I$ the distribution of $X_{I_0}$ is $\Bbb P_{I_0}$. 

**Kolmogorov Consistency Theorem V2:** Let $I$ be a set, let $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I}$ be an indexed family of measurable spaces, and let ${\mathscr I} := [I]^{<\omega}\setminus\{\varnothing\}$. We define product measurable spaces $(\Omega, {\mathscr A})$ to be the product of $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I}$ and $(\Omega_{I_0}, {\mathscr A}_{I_0})$ to be the product $\{(\Omega_i, {\mathscr A}_i)\}_{i\in I_0}$, plus projections $X_{I_0}: \Omega\to \Omega_{I_0}$ and $\text{proj}_{I_2, I_1}; \Omega_{I_1} \to\Omega_{I_2}$ where $I_0, I_1, I_2\in \mathscr I$ and $I_2\subseteq I_1$. Let $\set{\Bbb P_{I_0}}_{I_0\in \mathscr I}$ be an indexed family of probability measures on the spaces $\set{(\Omega_{I_0}, {\mathscr A}_{I_0})}_{I_0\in \mathscr I}$. If
- that each $\Omega_i$ is a universally measurable subset of some compact metric space $K_i$, and ${\mathscr A}_i$ is the trace of $\mathcal B(K_i)$ on $K_i$,
- the measures $\set{\Bbb P_{I_0}}_{I_0\in \mathscr I}$ are consistent, meaning that if $I_1, I_2\in\mathscr I$ and $I_2\subseteq I_2$, then $$\Bbb P_{I_2} = \Bbb P_{I_1} \text{proj}_{I_2, I_1}^{-1},$$
then there is a unique probability measure $\Bbb P$ on $(\Omega, {\mathscr A})$ such that for each $I_0\in \mathscr I$ the distribution of $X_{I_0}$ is $\Bbb P_{I_0}$. 