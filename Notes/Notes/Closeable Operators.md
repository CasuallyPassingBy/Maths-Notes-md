---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Bounded Linear Operators]]

**Def:** Let $X$ and $Y$ be Banach spaces, let $\text{dom}(A)\subseteq X$ be a linear subspace, and let $A: \text{dom}(A) \to Y$ be a linear operator. The operator $A$ is called *closeable* if there exists a closed linear operator $A': \text{dom}(A')\to Y$ on a subspace $\text{dom}(A')\subseteq X$ such that $$\text{dom}(A)\subseteq \text{dom}(A'), \qquad A'x = Ax \quad \text{for all }x\in \text{dom}(A). $$
**Characterization of Closeable Operators:** Let $X$ and $Y$ be Banach spaces, let $\text{dom}(A)\subseteq X$ be a linear subspace, and let $A: \text{dom}(A) \to Y$ be a linear operator. Then the following are equivalent.
- $A$ is closeable.
- The projection $\pi_X: \text{cl}_{X\times Y}(\text{graph}(A)) \to X$ onto the first factor is injective.
- If $(x_n)_{n<\omega}$ is a sequence in $\text{dom}(A)$ and $y\in Y$ is a vector such that $\lim_{n \to\infty} x_n = 0$ and $\lim_{n\to\infty}Ax_n = y$, then $y = 0$.

**Prop:** Let $X$ be a real Banach space, let $Y\subseteq X$ be a linear subspace, and let $\varphi:Y\to \Bbb R$ be a linear functional. Then $\varphi$ is closeable iff $\varphi$ is bounded. 

**Cor:** Let $H$ be a Hilbert space and let $A: \text{dom}(A) \to H$ be a linear operator, defined on a dense linear subspace, defined on a dense linear subspace $\text{dom}(A) \subseteq H$. Suppose $A$ is *symmetric*, then $A$ is closeable.  

**Prop:** Let $\Omega\subseteq \Bbb R^n$ be a nonempty, fix a constant $1<p<\infty$, and consider the Banach space $X: L^p(\Omega)$. Then the space $\text{dom}(A) := \mathcal C^\infty_c(\Omega)$ of smooth function with compact support in a dense linear subspace of $L^p(\Omega)$. Let $m\in \Bbb N^+$ and, for every multi-index $\alpha\in \Bbb N^n_0$ with $|\alpha|\le m$, let $a_\alpha: \Omega\to\Bbb R$ a smooth function. Define the operator $A: \mathcal C^\infty_c(\Omega) \to L^p(\Omega)$ by $$Au := \sum_{|\alpha| \le m} a_\alpha \partial^\alpha u. $$Then $A$ is cloesable. We see that the *formal adjoint* of $A$ as the operator $B: \mathcal C^\infty_c(\Omega)\to L^q(\Omega)$, given by $$Bv := \sum_{|\alpha| \le m}(-1)^{|\alpha|} \partial ^{\alpha}(a_\alpha v) $$for $v\in \mathcal C^\infty_c(\Omega)$. 