---
tags:
  - FunctionalAnalysis
---

Subjects: [[Functional Analysis]]
Links: [[Dual Vector Spaces]], [[Bounded Linear Operators]], [[Normed Vector Spaces]], [[Hanh-Banach Theorem and Convex Separation]]

**Def:** Let $V$ be a normed vector space. Let $V^* := \mathcal B(V, \Bbb F)$ be the space of bounded functionals from $V$ to its base field. We call $V^*$ the topological dual space of $V$, and its elements are called continuous functionals.

**Obs:** In the case where $V$ is finite dimensional then dual space $V'$ (also called the algebraic dual), and $V^*$ (the topological dual) are the same.

**Obs:** We see that $V^*$ is always a Banach space. 

**Prop:** Let $X$ be an infinite-dimensional normed vector space, and let $\varphi: X \to \Bbb R$ be a nonzero linear functional. The following are equivalent.
- $\varphi$ is bounded.
- The kernel of $\varphi$ is a closed linear subspace of $X$.
- The kernel of $\varphi$ is not dense in $X$.

**Obs:** If $H$ is a [[Hilbert Spaces|Hilbert space]], then we have a natural isometric isomorphism between $H$ and $H^*.$

**Def:** Let $V$ be a normed vector space, and let $v$ and $v_0, v_1, \dots$ belong to $V$. The sequence $(v_n)_{n<\omega}$ is said to *converge weakly* to $v$ if $\varphi(v) = \lim\limits_{n\to \infty} \varphi(v_n)$ holds for each $\varphi\in V^*$. 

**Obs:** Let $V$ be a normed vector space, and let $v$ and $v_0, v_1, \dots$ belong to $V$. If $(v_n)_{n<\omega}$ converges to $v$ in norm $\left(\lim\limits_{n\to\infty}\|v_n - v\| = 0\right)$, then $(v_n)_{n<\omega}$ converges weakly to $v$. 

**Def:** Let $V$ be a normed vector space, and let $\varphi$ and $\varphi_0, \varphi_1, \dots$ belong to $V^*$. The sequence $(\varphi_n)_{n<\omega}$ is said to *converges in the weak$^*$-topology* to $\varphi$ if $\varphi(v) = \lim\limits_{n\to \infty} \varphi_n(v)$ holds for each $v\in V$. That is, convergence in the point-wise sense. In this case, we write $\varphi_n \stackrel{w^*}{\longrightarrow}\varphi$ as $n \to \infty.$This definition also applies to nets not just sequences. 


**Example:** 
- Let $(X, {\mathscr A}, \mu)$ be a measure space, let $p$ satisfy $1 < p <\infty$, and $q$ be its harmonic conjugate. Then the dual of $L^p(X, {\mathscr A},\mu)$ is isometrically isomorphic to $L^q(X, {\mathscr A}, \mu)$.
	- Let $1 < p<\infty$ and $q$ its harmonic conjugate, then the dual of $\ell^p$ is isometrically isomorphic to $\ell^q$. 
	- Let $c_0 := \{(x_n)_{n<\omega} \in \ell^\infty \mid \lim_{n\to \infty} x_n = 0\}$. We know that $c_0$ is a Banach space. We know that $(c_0)^* \cong \ell^1$.
- Let $X$ be a locally compact Hausdorff space. Then the map that takes finite signed, or complex, regular Borel measure $\mu$ to the functional $f\mapsto \int f\, d\mu$ is an isometric isomorphism of the Banach space $M_r(X, \Bbb R)$, or $M_r(X, \Bbb C)$, onto the dual of the Banach space $\mathcal C_0(X)$, or $\mathcal C_0(X, \Bbb C)$. 
- Let $X$ be a locally compact Hausdorff space, and let $\mu$ be a regular Borel measure on $X.$ For each $f\in \mathscr L^1(X, \mathcal B(X), \mu, \Bbb F)$ define a finite signed or complex measure $\nu_f$ on $(X, \mathcal B(X))$ by means of the formula $\nu_f(A) := \int_A f\, d\mu$. Then the map $f\mapsto \nu_f$ induces a linear isometry of $L^1(X, \mathcal B(X), \mu, \Bbb F)$ onto the subspace $M_r(X, \Bbb F)$ of those $\nu$ that are absolutely continuous with respect to $\mu$. 
- Let $X$ be a compact Hausdorff space, let $\mathcal B_0(X)$ be the Baire $\sigma$-algebra on $X$, and let $\mathcal C(X, \Bbb F)$ the space of all continuous real/complex-valued functions on $X$. We see that the map that assigns to a finite signed/complex measure $\mu$ on $(X, \mathcal B_0(X))$ the functional $f\mapsto \int f\,d\mu$ is an isometric isomorphism of $M(X, \mathcal B_0(X), \Bbb F)$ onto $\mathcal C(X, \Bbb F)$. 

We want to introduce an alternative notation for the elements of the dual space. Denoted a a bounded linear functional on $X$ by $x^*:X \to\Bbb R$ and denote the value of this linear functional on an element $x\in X$ by $$\langle x^*, x\rangle := x^*(x). $$This notation is reminiscent of the inner product on a Hilbert space and there is in fact some parallels between the parings $$X^*\times X \to \Bbb R: (x^*, x) \mapsto \langle x^*, x\rangle  $$and inner products on Hilbert spaces. We see that$$|\langle x^*, x\rangle | \le \|x^*\| \|x\| $$for all $x^*\in X^*$ and all $x\in X$, in analogy to the Cauchy-Schwarz inequality. 

Recall the definition of the [[Dual Vector Spaces#^500dc6|annihilator]]

**Def:** Let $X$ be a normed space and let $A$ and $B$ be subsets of $X$ and $X^*$, respectively. We define $A^\bot$ and $^\bot B$ by the formulas$$ \begin{align*}
A^\bot &:= \{x^*\mid x^*\in X^*, \langle x^*, x\rangle = 0\text{ for each }x\in A\}; \\ 
^\bot B &:= \{x\mid x\in X, \langle x^*, x\rangle = 0 \text{ for each }x^* \in B\}.
\end{align*}
$$Then $A^\bot$ is the *annihilator of $A$ in $X^*$*, while $^\bot B$ is the *annihilator of $B$ in $X$*.

**Prop:** Let $X$ be a normed space and let $A$ and $B$ be subsets of $X$ and $X^*$ respectively.
- $A^\bot$ and $^\bot B$ are closed subspaces of $X^*$ and $X$ respectively.
- $^\bot(A^\bot) = [A]$.
- If $A$ is a subspace of $X$, then $^\bot(A^\bot) = \overline A$.

**Th:** Let $X$ be a real normed vector space, let $Y\subseteq X$ be a linear subspace, and let $x_0\in X\setminus \overline Y$. Then $$\delta:= d(x_0, Y) := \inf_{y\in Y}\|x_0-y\| >0 $$and  there exists a bounded linear functional $x^*\in Y^0$ such that $$\|x^*\| = 1, \qquad \langle x^*, x_0\rangle = \delta. $$
**Cor:** Let $X$ be a real/complex normed vector space and let $x_0\in X$ be a nonzero vector. Then there exists a bounded linear functional $x^*\in X^*$ such that $$\|x^*\| = 1, \qquad \langle x^*, x_0\rangle =\|x_0\|. $$
**Cor:** Let $X$ be a real/complex normed vector space, let $Y\subseteq X$ be a linear subspace, and let $x\in X$. Then$$x\in \overline Y \quad \iff\quad \langle x^*, x\rangle=0 \;  \text{ for all } x^* \in Y^\bot.$$
**Cor:** Let $X$ be a real/complex normed vector space and let $Y\subseteq X$ be a linear subspace. Then $Y$ is dense in $X$ iff $Y^\bot = \{0\}$. 

**Cor:** Let $X$ be a real/complex normed vector space and let $Y\subseteq X$ be a linear subspace. Then the following hold.
- The linear map $$X^* /Y^\bot \to Y^*: [x^*] \mapsto x^*|_Y $$is an isometric isomorphism.
- Assume $Y$ is closed and let $\pi:X \to X/Y$ be the canonical projection, given by $\pi(x):= x+Y$ for $x\in X$. Then the linear map $$(X/Y)^* \to Y^\bot: \varphi \mapsto \varphi\circ \pi $$is an isometric isomorphism.

**Cor:** Let $X$ be a real normed vector space and let $Y\subseteq X$ be a closed linear subspace. Then $$\inf_{\xi^*\in Y^\bot} \|x^* + \xi^*\| = \sup_{y \in Y\setminus\{0\}} \frac{\langle x^*, y\rangle}{\|y\|}\quad \text{for all }x^*\in X^*,$$and $$\|x^*\| = \sup_{x\in X\setminus Y} \frac{\langle x^*, x\rangle}{\inf_{y\in Y} \|x+y\|} \quad \text{for all }x^*\in Y^\bot.$$
