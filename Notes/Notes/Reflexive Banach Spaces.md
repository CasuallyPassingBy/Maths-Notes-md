---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Topological Dual Vector Space]], [[Hanh-Banach Theorem and Convex Separation]]

**Def:** Let $X$ be a real normed vector space. The *bidual space* of $X$ is the dual of the dual space and its denoted by $$X^{**} := (X^*)^*. $$Similarly, the *third dual* of $X$ is $(X^{**})^*$ and is denoted by $X^{***}$ or $X^{(3)}$. The $(n+1)$th *dual* $X^{(n+1)}$ of $X$ is then defined inductively to be $(X^{(n)})^*$. 

There is a natural map $\iota: X \to X^{**}$ which assigns to every element $x\in X$ the linear functional $\iota(x): X^*\to\Bbb R$ whose value at $x^*$ is obtained by evaluating the bounded linear functional $x^*: X \to\Bbb R$ at the point $X$. Thus the map $\iota: X\to X^{**}$ is defined by $$\iota(x) (x^*) := \langle x^*, x\rangle $$for $x\in X$ and $x^*\in X^*$. 

**Lemma:** Let $X$ be a real normed vector space. Then the linear map $\iota:X \to X^{**}$ is an isometric embedding. In particular, $$\|x\| = \sup_{x^*\in X\setminus \{0\}} \frac{|\langle x^*, x\rangle |}{\|x^*\|} $$for all $x\in X$.

**Cor:** Let $X$ be a real normed vector space and let $Y\subseteq X$ be a closed liner subspace. Then, for every $x\in X$, $$\inf_{y\in Y}\|x+y\| = \sup_{x^*\in Y^0\setminus \{0\}} \frac{|\langle x^*, x\rangle|}{\|x^*\|}.$$
**Th:** Let $X$ be a normed space. Then there is a Banach space $Y$ and an isometric isomorphism $T:X \to Y$ such that $T[X]$ is dense in $Y$  Furthermore, the space $X^*$ is isometrically isomorphic to $Y^*$. If $Z$ is another Banach space such that there is an isometric isomorphism from $X$ onto a dense subset of $X$, then $Z$ is isometrically isomorphic to $Y$.

**Def:** A real normed vector space $X$ is called *reflexive* if the isometric embedding $\iota:X \to X^{**}$ defined $\iota(x)(x^*) := \langle x^*, x\rangle$ is bijective. A reflexive normed vector space is necessarily complete.

**Lemma:** Let $Y$ be a subspace of a normed space $X$ and let $\iota$ be the natural map from $X$ to $X^{**}$. Then $Y$ is reflexive iff $\iota[Y] = Y^{\bot\bot}$. 

**Th:** Let $X$ be a Banach space. Then the following hold.
- $X$ is reflexive iff $X^*$ is reflexive.
- If $X$ is reflexive and $Y\subseteq X$ is a closed linear subspace, then the subspace $Y$ and the quotient space $X/Y$ are reflexive.

**Examples:**
- Every finite-dimensional normed vector space $X$ is reflexive.
- Every [[Hilbert Spaces|Hilbert space]] $H$ is reflexive. 
- Let $(M, {\mathscr A}, \mu)$ be a measure space and let $1<p, q<\infty$ such that $\frac1p +\frac1q = 1$. Then $L^p(X, {\mathscr A},\mu) = (L^q(X, {\mathscr A}, \mu))^*$, and this implies that the Banach space $L^p(X, {\mathscr A}, \mu)$ is reflexive. 
- Let $c_0\subseteq \ell^\infty$ be the subspace of sequences $x= (x_n)_{n<\omega}$ of real numbers that converge to zero, equipped with the supremum norm. Then map $\ell^1 \to c_0^*: y \mapsto \Lambda_y$, which assigns to every sequence $y = (y_n)_{n<\omega}\in\ell^1$ the bounded linear functional $\Lambda_y: c_0\to \Bbb R$ defined by $\Lambda_y(x) := \sum_{n<\omega} x_ny_n$ for $x = (x_n)_{n<\omega}\in c_0$, is Banach space isometry. This implies that $$c_0^{**} \cong (\ell^1)^*\cong \ell^\infty,$$and so $c_0$ is not reflexive.
- The Banach space $\ell^1$ is not reflexive.
- Let $X$ be a locally compact Hausdorff space. Then the map that takes finite signed, or complex, regular Borel measure $\mu$ to the functional $f\mapsto \int f\, d\mu$ is an isometric isomorphism of the Banach space $M_r(X, \Bbb R)$, or $M_r(X, \Bbb C)$, onto the dual of the Banach space $\mathcal C_0(X)$, or $\mathcal C_0(X, \Bbb C)$. 
- Let $K$ be a compact topological space and let $X = \mathcal C(K)$ be the Banach space of continuous real valued functions on $K$ is an infinite set. Let $A:= \{a_0, a_1, \dots, \}\subseteq K$ be countable infinite subset such that $(a_n)_{n<\omega}$ is a Cauchy sequence $a_i \neq a_j$ for $i \neq j$. Then $\mathcal C_A(K) := \{f\in \mathcal C(K) \mid f|_A = 0\}$ is a closed linear subspace of $\mathcal C(M)$ and the quotient $\mathcal C(K)/\mathcal C_A(K)$ is isometrically isomorphic to the space $c$ of convergent of real numbers via $\mathcal C(K)/\mathcal C_A(K) \to c: [f] \mapsto (f(a_n))_{n<\omega}$. The Banach space $c$ is not reflexive, because the closed subspace $c_0\subseteq c$ is not reflexive. Hence $\mathcal C(K)/\mathcal C_A(K)$ is not reflexive and so $\mathcal C(K)$ is not reflexive.
- The dual space of the Banach space $\mathcal C(K)$ is isomorphic to the Banach space $\mathcal M(K)$ of signed Borel measures on $M$. Since $\mathcal C(K)$ is not reflexive, neither is the space $\mathcal M(K)$.

**Obs:** Thus a Banach space $X$ is separable iff there exists a sequence $(e_n)_{n<\omega}$ in $X$ such that the linear subspace of all (finite) linear combinations of the $e_n$ is dense in $X$. If such a sequence exists, the required dense subset can be constructed as the set of all rational linear combinations of the $e_n$.

**Th:** Let $X$ be a normed space. If $X^*$ is separable, then $X$ is separable. 

**Cor:** Let $X$ be a normed space. If $X$ is reflexive and separable, then $X^*$ is separable.

**Examples:**
- Every finite-dimensional Banach space is separable.
- The space $\ell^p$ is separable for $1\le p<\infty$, and $(\ell^1)^* \cong \ell^\infty$ is not separable. The subspace $c_0\subseteq \ell^\infty$ of all sequences that converge to zero is separable.
- Let $M$ be a second countable locally compact Hausdorff space. If $\mu$ is a locally finite Borel measure, then $L^p(X, \mathcal B(X), \mu)$ is separable for $1\le p<\infty$.
- Let $(M, d)$ be a compact metric space. Then the Banach space $\mathcal C(M)$ of continuous functions with the supremum norm is separable. 

**Prop:** Let $X$ be a normed vector space and let $Y\subseteq X$ be a closed subspace. If $Y$ and $X/Y$ are reflexive, then $X$ is also reflexive. 

**[[Eberlein-Šmulian Theorem]]**: Let $X$ be a Banach space and let $B = \{x\in B\mid \|x\| \le 1\}$ be the closed unit ball. Then the following are equivalent.
- $X$ is reflexive.
- $B$ is weakly compact.
- $B$ us sequentially weakly compact.
- Every bounded sequence in $X$ has a weakly convergence subsequence. 

Here weakly, means us of the [[weak topology on normed spaces]].