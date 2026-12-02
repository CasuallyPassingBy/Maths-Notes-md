---
tags:
  - MeasureTheory
---
Subjects: [[Measure Theory]]
Links: [[Measures]], [[Measure Spaces and Measurable Spaces]], [[Lebesgue Integral on Measure Spaces]], [[Measurable Functions]], [[Finite Product of Measures]], [[Universally Measurable Sets]]

**Def:** Let $(X, {\mathscr A})$ and $(Y, {\mathscr B})$ be measurable spaces. A function $K: X\times {\mathscr B}\to [0,\infty]$ is called a *kernel* from $(X, {\mathscr A})$  to $(Y, {\mathscr B})$ if
- for each $x\in X$, the function $B\mapsto K(x, B)$ is a measure on $(Y, {\mathscr B})$, and
- for each $B\in\mathscr B$, the function $x\mapsto K(x, B)$ is $\mathscr A$-measurable.

**Prop:** Suppose that $K$ is a kernel form $(X, {\mathscr A})$  to $(Y, {\mathscr B})$, that $\mu$ is a measure on $(X, {\mathscr A})$, and that $f: Y \to [0,\infty]$ is $\mathscr B$-measurable. Then the following statements are true
- $\nu(B) = \int K(x, B)\, \mu(dx)$ is a measure on $(Y, {\mathscr B})$. 
- $x\mapsto \int f(y)K(x, dy)$ is an $\mathscr A$-measurable function on $X$.
Moreover, we know that  $$\int f(y)\,\nu(dy) = \int\left(\int f(y)K(x, dy)\right)\,\mu(dx).$$
We can write the measure $\nu$ as $\mu K$ to make it clear the relationship with the kernel. 

**Prop:** Suppose that $K$ is a kernel form $(X, {\mathscr A})$  to $(Y, {\mathscr B})$, that $\mu$ is a finte measure on $(X, {\mathscr A})$, that $\sup\{K(x, Y) \mid x\in X\}$ is finte, and that $f: Y \to \overline{\Bbb R}$ is bounded and $\mathscr B$-measurable. We define the measure $\nu: {\mathscr B}\to [0,\infty]$ to be $\nu(B) := \int K(x, B)\,\mu(dx)$. Then
- $x\mapsto \int  f(y)K(x, dy)$ is a bounded $\mathscr A$-measurable function on $X$, and
$$\int f(y)\,\nu(dy) = \int\left(\int f(y)K(x, dy)\right)\,\mu(dx).$$

**Prop:** Let $(X, {\mathscr A})$ and $(Y, {\mathscr B})$ be measurable spaces, and let $K$ be a kernel from $(X, {\mathscr A})$ to $(Y, {\mathscr B})$ such that $K(x, Y)$ is finite for each $x\in X$. 
- The formula $(x, E) \mapsto K(x, E_x)$ defines a kernel from $(X, {\mathscr A})$ to $(X\times Y, {\mathscr A\otimes B})$.
- If $\mu$ is a measure on $(X, {\mathscr A})$, then  $$\nu(E):= \int K(x, E_x)\, \mu(dx) $$defines a measure on $\mathscr A\otimes B$.
- If, in addition, $f:X\times Y\to [0,\infty]$ is $\mathscr A\otimes B$-measurable then, $x\mapsto \int f(x, y)\, K(x, dy)$ is $\mathscr A$-measurable, and $$\int f\, d\nu = \int_X\left(\int_Y f(x, y)\, K(x, dy)\right)\, \mu(dx).$$

**Prop:** Let $(X, {\mathscr A})$ and $(Y, {\mathscr B})$ be measurable spaces, and let $K$ be a kernel from $(X, {\mathscr A})$ to $(Y, {\mathscr B})$ such that $\sup\{K(x, Y) \mid x\in X\}$ is finite. For each $x\in X$ let $B \mapsto \overline K(x, B)$ be the restriction to $\mathscr B_*$ of the completion of the measure $B \mapsto K(x, B)$. Finally, for each finite measure $\mu$ on $(X, {\mathscr A})$ let $\mu K$ be the measure on $(Y, {\mathscr B})$ defined by $$(\mu K) (B) := \int K(x, B) \, \mu(dx).$$
- We see that $(x, B) \mapsto \overline K(x, B)$ is a kernel from $(X, {\mathscr A}_*)$ to $(Y, {\mathscr B}_*)$. 
- Suppose that $\mu$ is a finite measure on $(X, {\mathscr A})$ and $\overline \mu$ and $\overline{\mu K}$  are the restrictions to ${\mathscr A}_*$ and $\mathscr B_*$ of the completions of $\mu$ and $\mu K$. We see that $$\overline{\mu K} (B) = \int \overline K(x, B)\, \overline\mu(dx) $$holds for each $B\in \mathscr B_*$. 