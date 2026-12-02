---
tags:
  - MeasureTheory
---
Subjects: [[Measure Theory]]
Links: [[Measures]], [[Measure Spaces and Measurable Spaces]]

**Def:** Let $(X, {\mathscr A})$ be a measurable space. A subset $X$ is *universally measurable* with respect to $(X, {\mathscr A})$ if it is $\mu$-measurable for every finite measure $\mu$ on $(X, {\mathscr A})$. Let $\mathscr A_*$ be the family of all universally measurable subsets of $X$. 

**Obs:** Then ${\mathscr A}_* =\bigcap_\mu {\mathscr A}_\mu$, where $\mu$ ranges over the family of finite measures on $(X, {\mathscr A})$; hence $\mathscr A_*$ is a $\sigma$-algebra. It is easy to check that for each finite measure $\mu$ on $(X, {\mathscr A})$ there is a unique measure on $(X, {\mathscr A}_*)$ that agrees on $\mathscr A$ with $\mu$. 

**Prop:** Let $(X, {\mathscr A})$ be a measurable space. 
- $({\mathscr A}_*)_* = \mathscr A_*$.
- If $\mu$ is a finite measure on $(X,{\mathscr A})$, then $({\mathscr A}_\mu)_* = \mathscr A_\mu$. 

**Prop:** Let $(X, {\mathscr A})$ be a measurable space.
- A function $f:X\to \overline{\Bbb R}$ is $\mathscr A_*$-measurable iff for each finite measure $\mu$ on $(X, {\mathscr A})$ there are $\mathscr A$-measurable functions $f_0, f_1: X\to \overline{\Bbb R}$ that satisfy $f_0 \le f \le f_1$ everywhere on $X$ and are equal to one another $\mu$-almost everywhere on $X$.
- If $f:X \to \overline{\Bbb R}$ is $\mathscr A_*$-measurable and if the functions $f_0$ and $f_1$ above are independent of the chosen metric, then $f$ is $\mathscr A$-measurable. 
