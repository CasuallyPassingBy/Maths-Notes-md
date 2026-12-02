---
tags:
  - MeasureTheory
  - FunctionalAnalysis
---
Subjects: [[Measure Theory]], [[Functional Analysis]]
Links: [[Lebesgue Integral on Measure Spaces]], [[Normed Vector Spaces|Banach Spaces]], [[Measurable Functions]], [[Measure Spaces and Measurable Spaces]], [[Hanh-Banach Theorem and Convex Separation]], [[Topological Dual Vector Space]], [[Signed and Complex Measures]], [[Integral of Vector Valued functions of R]], [[Integral of Vector Valued functions of Rn]]

**Def:** Let $(X, {\mathscr A})$ be a measurable space, and let $E$ be a real or complex Banach space, and let $\mathcal B(E)$ be $\sigma$-algebra of Borel subsets of $E$. A function $f:X \to E$ is *Borel measurable* if it is measurable with respect to $\mathscr A$ and $\mathcal B(E)$, and is *strongly measurable* if it is Borel measurable and has a separable range. The function $f$ is *simple* if it has only finitely many values. 

**Obs:** A simple function is strongly measurable iff it is Borel measurable.

**Obs:** If $f$ is Borel measurable, then $x\mapsto \|f(x)\|_E$ is $\mathscr A$-measurable.

**Note:** If $E$ is separable, then every $E$-valued Borel measurable is strongly measurable. On the other hand, if $E$ is not separable and if $(X, {\mathscr A}) = (E, \mathcal B(E))$, then the identity from $X$ to $E$ is Borel measurable, but is not strongly measurable.

**Prop:** Let $(X, {\mathscr A})$ be a measurable space, and let $E$ be a Banach space. Then
- the collection of Borel measurable functions from $X$ to $E$ is closed under the formation of pointwise limits, and
- the collection of strongly measurable functions from $X$ to $E$ is closed under the formation of pointwise limits.

**Prop:** Let $(X, {\mathscr A})$ be a measurable space, let $E$ be a Banach space, and let $f:X \to E$ be strongly measurable. Then there is a sequence $(f_n)_{n<\omega}$ of strongly measurable functions such that $$f(x) = \lim_{n\to\infty}  f_n(x) \quad \text{and} \quad  \|f_n(x) \|_E \le \|f(x)\|_E \quad \text{ for } n<\omega \text{ hold at each } x\in X.$$
**Cor:** Let $(X, {\mathscr A})$ be a measurable space, and let $E$ be a Banach space. The set of all strongly measurable functions from $X$ to $E$ is a vector space. 

**Def:** Let $(X, {\mathscr A},\mu)$ be a measure space and let $E$ be a Banach space. A function $f:X \to E$ is *integrable*, or *strongly integrable* or *Bochner integrable* if it is strongly measurable and the function $x\mapsto \|f(x)\|_E$ is integrable.

First suppose that $f:X \to E$ is simple and integrable. Let $a_1, \dots, a_n$ be the nonzero values of $f$, and suppose that these values are attained on the sets $A_1, \dots, A_n$. Then we see that $$\int f\,d\mu := \sum_{i = 1}^n a_i \mu(A_i),$$we see that $$\left\|\int f\, d\mu\right\|_E \le \int \|f\|_E\, d\mu.$$
We see that if $f$ and $g$ are simple integrable functions and $a$ and $b$ are scalars from the corresponding field, then $af+bg$ is a simple integrable function, and $$\int af+bg\, d\mu = a\int f\, d\mu + b\int g\, d\mu. $$
Now suppose that $f$ is an arbitrary integrable function. We choose a sequence $(f_n)_{n<\omega}$ of simple integrable functions such that $f(x) = \lim_{n\to\infty}f_n(x)$ holds at each $x\in X$ and such that the function $x\mapsto \sup_{n<\omega} \|f_n(x)\|_E$ is integrable. The dominated convergence theorem for real-valued functions implies that $\lim_{n\to\infty} \|f_n- f\|_E\, d\mu = 0$ and hence that $\lim_{n, m\to\infty}\int \|f_m-f_n\|_E\, d\mu = 0$. Thus, $(\int f_n\, d\mu)_{n<\omega}$ is a Cauchy sequence in $E$, and so is convergent. The *integral*, or *Bochner integral*, of $f$, written $$\int f\, d\mu, $$is defined to be the limit of the sequence $(\int f_n\, d\mu)_{n<\omega}$. 

**Prop:** Let $(X, {\mathscr A}, \mu)$ be a measure space, and let $E$ be a Banach space. Suppose that $f, g\in X \to E$ are integrable and that $a$ and $b$ are scalars, then $af+bg$ is integrable and $$\int af+bg\, d\mu = a\int f\, d\mu + b\int g\, d\mu. $$
**Prop:** Let $(X, {\mathscr A}, \mu)$ be a measure space, and let $E$ be a Banach space. If $f: X \to E$ is integrable, then $$\left\|\int f\, d\mu\right\|_E \le \int \|f\|_E\, d\mu. $$
**Lebesgue's Dominated Convergence Theorem on Banach Spaces:** Let $(X, {\mathscr A}, \mu)$ be a measure space, let $E$ be a Banach space, and let $g: X \to [0,\infty]$ be an integrable function. Suppose that $f$ and $(f_n)_{n<\omega}$ be strongly measurable $E$-valued functions on $X$ such that the relations $$f(x) = \lim_{n\to\infty} f_n(x) \quad \text{and}\quad \|f_n(x)\|_E \le \|g(x)\|_E  \quad \text{for }n<\omega $$hold at almost every $x\in X$. Then $f$ and $f_0, f_1, \dots$ are integrable and $$\int f\, d\mu = \lim_{n\to \infty} \int f_n\, d\mu.$$
**Def:** Let $\mathscr L^1(X, {\mathscr A}, \mu; E)$ be the set of all $E$-valued integrable functions on $X$. 

**Obs:** Then $\mathscr L^1(X, {\mathscr A}, \mu; E)$ is a vector space. It is easy to check that the collection $L^1(X, {\mathscr A}, \mu; E)$ of equivalence classes of elements of $\mathscr L^1(X, {\mathscr A}, \mu; E)$ can be made into a vector space in the natural way, and the formula $$\|f\|_1 := \int \|f\|_E\, d\mu  $$induces a norm on $L^1(X, {\mathscr A}, \mu;E)$, and of course a seminorm on $\mathscr L^1(X, {\mathscr A}, \mu; E)$. We can extend the proof for $L^p$ spaces, that $L^1(X, {\mathscr A}, \mu;E)$ is complete under $\|\cdot\|_ 1$. In general, we can define the analogue of $L^p$ but with $E$-valued functions. These spaces are called [[Bochner Spaces]]. 

**Prop:** Suppose that $(X, {\mathscr A}, \mu)$ is a measure space and that $E$ is a Banach space. Let $f:X \to E$ be a function for which there is a sequence $(f_n)_{n<\omega}$ of strongly measurable simple functions such that $f(x) = \lim_{n\to\infty} f_n(x)$ holds at $\mu$-almost every $x\in X$. The following are true
- $f$ need not have a separable range.
- There is a strongly measurable function $g:X \to E$ that agrees with $f$ $\mu$-almost everywhere.
- The function $x\mapsto \|f(x)\|_E$ is measurable with respect to the completion ${\mathscr A}_\mu$ of $\mathscr A$ under $\mu$.
- If $\overline \mu$ is the completion of $\mu$ and $\int \|f\|_E\, d\overline \mu$ is finite, then we can define $$\int f\, d\mu := \int g\, d\mu. $$
**Lemma:** Let $E$ be a separable normed vector space. Then there is a sequence $(\varphi_n)_{n<\omega}$ of elements of $E^*$ such that $$\|y\|_E = \sup\{|\varphi_n(y)|\mid n<\omega\} $$holds for each $y\in E$. 

**Th:** Let $(X, {\mathscr A})$ be a measurable space, and let $E$ be a Banach space. A function $f:X \to E$ is strongly measurable iff
- the image $f[X]$ of $X$ under $f$ is separable, and
- for each $\varphi\in E^*$ the function $\varphi\circ f$ is $\mathscr A$-measurable. 

**Prop:** Let $(X, {\mathscr A}, \mu)$ be a measure space, let $E$ be a Banach space, and let $f:X \to E$ be integrable. Then $$\int \varphi \circ f\, d\mu = \varphi\left(\int f\, d\mu\right) $$holds for each $\varphi\in E^*$.

**Prop:** Let $(X, {\mathscr A}, \mu)$ be a measure space, let $E$ be a Banach space, and let $f:X \to E$ be Bochner integrable. Then $\int f\, d\mu$ is the *only* element $x_0$ of $E$ that satisfies $$\varphi(x_0) = \int \varphi\circ f\, d\mu$$for each $\varphi\in E^*$.

**Def:** Let $(X, {\mathscr A})$ be a measurable space, and let $E$ be a Banach space. An $E$-valued measure on $(X, {\mathscr A})$ is a function $\nu: {\mathscr A}\to E$ such that $\nu(\varnothing) =0$ and such that $\nu(\bigcup_{n<\omega} A_n) = \sum_{n<\omega} \nu(A_n)$ holds for each infinite sequence $(A_n)_{n<\omega}$ of disjoint sets in $\mathscr A$. The *variation* $|\nu|: A \to [0,\infty]$ of the $E$-valued measure $\nu$ is defined by letting $$|\nu|(A) := \sup\left\{\left.\sum_{i = 1}^n \|\nu(A_i)\|_E\; \right\rvert\; \{A_i\}_{i = 1}^n \text{ is a finite partition of }A \text{ into }{\mathscr A}\text{-measurable sets} \right\}$$
We see that an $E$-valued measure is a generalization of signed or complex measure. 

**Def:** To be fully precise, vector measure absolute continuity is usually defined via total variation: $\nu \ll \mu$ iff $\vert{}\nu\vert{}(A) = 0$ whenever $\mu(A) = 0$.

**Prop:** We know that the variation of an $E$-valued measure on $(X, {\mathscr A})$ is a positive measure on $(X, {\mathscr A})$.

**Prop:** Let $(X, {\mathscr A}, \mu)$ be a measure space, let $E$ be a Banach space, and let $f:X \to E$ be Bochner integrable. Define $\nu:A \to E$ by $\nu(A) := \int \chi_A f\, d\mu.$ The following statements are true.
- $\nu$ is an $E$-valued measure on $(X, {\mathscr A})$.
- The variation $|\nu|$ of $\nu$ is finite.
- This induced measure $\nu$ is also $\mu$-absolutely continuous, $\nu \ll \mu$, since $|\nu|(A) = \int_A \|f\|_E\,d\mu$, which vanishes whenever $\mu(A) = 0$. 

**Obs:** We can get that the [[Absolute Continuity of Measures|Radon-Nikodym theorem]] fails for the Bochner integral.

**Def:** A Banach space $E$ has the Radon-Nikodym Property (RNP) if, for every finite measure space $(\Omega, \Sigma, \mu)$ and every vector measure $m: \Sigma\to E$ that is $\mu$-absolutely continuous ($m \ll \mu$) and of bounded variation there exists a Bochner-integrable function $f:\Omega\to E$ such that$$m(A) = \int_A f\, d\mu \qquad \text{for all }A\in \Sigma. $$
