---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Bounded Linear Operators]], [[Axiom of Choice]], [[Ordered Vector Spaces]], [[Topological Dual Vector Space]]

**Lemma:** Let $X$ be a normed vector space and let $p: X \to \Bbb R$ be a sublinear functional. Let $Y\subseteq X$ be a linear subspace and let $\phi: Y \to \Bbb R$ be a linear functional such that $\phi(x) \le p(x)$ for all $x\in Y$. Let $x_0\in X\setminus Y$ and define $Y' := Y \oplus \Bbb Rx_0$. Then there exists a linear functional $\phi': Y' \to \Bbb R$ such that $\phi'|_Y = \phi$ and $\phi'(x) \le p(x)$ for all $x\in Y'$.

**Hanh-Banach Theorem:** Let $X$ be a normed vector space and let $p: X \to \Bbb R$ be a sublinear functional. Let $Y\subseteq X$ be a linear subspace and let $\phi: Y \to \Bbb R$ be a linear functional such that $\phi(x) \le p(x)$ for all $x\in Y$. Then there exists a linear functional $\Phi: X\to\Bbb R$ such that$$\Phi|_Y = \phi, \qquad \Phi(x) \le p(x) \quad\text{for all }x\in X. $$
**Cor:** Let $X$ be a normed vector space that doesn't consist of $0$ alone. Then for each $x\in E$ there is a continuous linear functional $\varphi$ on $X$ such that $\|\varphi\| = 1$ and $\varphi(x) = \|x\|$. 

**Cor (Real Case):** Let $X$ be a real normed vector space over $\Bbb R$ and let $Y$ be a linear subspace of $X$, let $\phi:Y \to \Bbb R$ be a linear functional, and let $c\ge 0$ such that $|\phi(x)| \le c\|x\|$ for all $x\in Y$. Then there exists a bounded linear functional $\Phi:X \to\Bbb R$ such that $$\Phi|_Y = \phi, \qquad |\Phi(x)| \le c\|x\| \quad\text{for all }x\in X.  $$
**Cor (Complex Case):** Let $X$ be a complex normed vector space, let $Y$ be a linear subspace of $X$, let $\psi: Y\to \Bbb C$ be a complex linear functional, and let $c\ge 0$ such that $|\psi(x)| \le c\|x\|$ for all $x\in Y$. Then there exists a bounded complex linear functional $\Psi:X \to \Bbb C$ such that  $$\Psi|_Y = \psi, \qquad |\Psi(x)| \le c\|x\| \quad\text{for all }x\in X.  $$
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

**Cor:** Let $X$ be a real normed vector space and let $Y\subseteq X$ be a closed linear subspace. Then $$\inf_{\xi^*\in Y^\bot} \|x^* + \xi^*\| = \sup_{y \in Y\setminus\{0\}} \frac{\langle x^*, y\rangle}{\|y\|}\quad \text{for all }x^*\in X^*,$$and$$\|x^*\| = \sup_{x\in X\setminus Y} \frac{\langle x^*, x\rangle}{\inf_{y\in Y} \|x+y\|} \quad \text{for all }x^*\in Y^\bot.$$

## Separation and Positive Functionals

**Hanh-Banach for Positive Linear Functionals:** Let $(X, \preceq)$ be an [[Ordered Vector Spaces|ordered vector space]] and let $P\subseteq X$ be the positive cone. Let $Y\subseteq X$ be a linear subspace satisfies
- For each $x\in X$ there exists a $y\in Y$ such that $x\preceq y$.
Let $\phi:Y \to \Bbb R$ be a positive linear functional, i.e. $\phi(y)\ge 0$ for all $y\in Y \cap P$. Then there exists a positive linear functional $\Phi:X \to\Bbb R$ such that $\Phi|_Y= \phi$. 

**Lemma:** Let $X$ be a normed vector space and let $A\subseteq X$ be a convex set. Then $\text{int}(A)$ and $\overline A$ are convex sets. Moreover, if $\text{int}(A) \neq\varnothing$ then $A\subseteq\overline{\text{int}(A)}$. 

**Lemma:** Let $X$ be a normed vector space, let $A\subseteq X$ be a convex set with nonempty interior, let $\varphi:X\to\Bbb R$ be bounded linear functional and let $c\in\Bbb R$ such that $\varphi(x) \ge c$ for all $x\in \text{int}(A).$ Then $\varphi(x) \ge c$ for all $x\in A$ and $\varphi(x) > c$ for all $x\in \text{int}(A)$. 

**Separation of Convex Sets:** Let $X$ be a real normed vector space and let $A, B\subseteq X$ be nonempty disjoint convex sets such that $\text{int}(A) \neq \varnothing$. Then there exists a nonzero bounded linear functional $\varphi:X\to\Bbb R$ and a constant $c\in\Bbb R$ such that $\varphi(x) \ge c$ for all $x\in A$ and $\varphi(x) \le c$ for all $x\in B$. Moreover, every such bounded linear functional satisfies $\varphi(x) > c$ for all $x\in \text{int}(A)$.

**Def:** Let $X$ be a real normed vector space. A *hyperplane* in $X$ is a closed linear subspace of codimension one. An *affine hyperplane* is a translate of a hyperplane. An *open half-space* is a set of the form $\{x\in X \mid \varphi(x) > c\}$ where $\varphi:X\to\Bbb R$ is a nonzero bounded linear functional and $c\in\Bbb R$.

**Prop:** We know that $H\subseteq X$ is an affine hyperplane iff there exists a nonzero bounded linear functional $\varphi:X \to\Bbb R$ and a real number $c\in\Bbb R$ such that $H = \varphi^{-1}\{c\}$. 

Let $X, A, B, \varphi, c$ be as in the theorem *Separation of Convex sets*. Then $H := \varphi^{-1}\{c\}$ is an affine hyperplane that separates the convex sets $A$ and $B$. It divides $X$ into two connected components such that the interior of $A$ is contained in one of them and $B$ is contained in the closure of the other.

**Cor:** Let $X$ be a real Banach space and let $A\subseteq X$ be an open convex set such that $0\notin A$. Let $Y\subseteq X$ a linear subspace such that $Y\cap A = \varnothing$. Then there is a hyperplane $H \subseteq X$ such that $Y\subseteq H$ and $H\cap A= \varnothing.$

**Cor:** Let $X$ be a real normed vector space and let $A\subseteq X$ be a nomepty open convex set. Then $A$ is the intersection of all open half-spaces containing $A$.

**Cor:** Let $X$ be a real normed vector space and let $A, B\subseteq X$ be nonempty disjoint convex sets such that $A$ is closed and $B$ is compact. Then there is a bounded linear functional $\varphi:X \to\Bbb R$ such that $$\inf_{x\in A} \varphi(x)>\sup_{y\in B}\varphi(y). $$
**Cor:** Let $X$ be a real nonempty vector space and let $A\subseteq X$ be a nonempty convex set. Then that $\overline A$ is the intersection of all closed half-spaces of $X$ containing $A$.

**Prop:** If $C$ is a nonempty convex set in a normed space $X$ and $x_0\in X$ such that $d(x_0, C)>0$, then there is a bounded linear functional $f$ on $X$ such that $\text{Re}f(x_0) > \sup\{\text{Re} f(x) \mid x\in C\}$. 

**Def:** Let $X$ be a normed vector spaces. A closed subspace $Y\subseteq X$ is called *complemented* if there exists closed subspace $Z\subseteq X$ such that $Y\cap Z = \{0\}$ and $X = Y \oplus Z$. A bounded linear operator $P:X \to X$ is called a *projection* if $P^2=P$. 

**Prop:** Let $X$ be a Banach space, let $Y \subseteq X$ be a closed linear subspace, and let $\pi:X \to X/Y$ be the canonical projection. The following statements are equivalent.
- $Y$ is complemented.
- There is a projection $P:X \to X$ such that $Y = P[X]$.
- There is abounded linear operator $T:X/Y\to X$ such that $\pi\circ T= \text{id}_{X/Y}$, meaning, the operator $T$ is the *right inverse* of $\pi$.

**Lemma:** Let $X$ be a normed vector spaces and let $Y\subseteq X$ be closed linear subspace such that $\dim Y<\infty$ or $\text{dim} X/Y <\infty$. Then $Y$ is complemented. 

**Def:** Let $H$ be an infinite-dimensional real Hilbert space. A sequence $(e_n)_{n<\omega}$  is $H$ is called a *countable orthonormal basis* if $$\begin{align*}
\langle e_i, e_j \rangle &= \delta_{ij} \qquad \text{for all }i, j <\omega, \\
\langle x, e_i\rangle &= 0 \quad \text{for all }i <\omega \implies x = 0.
\end{align*}
$$
If $(e_n)$ is an orthonormal basis, then $\{e_i\mid i <\omega\}$ is linearly independent, and the set $E := \text{span}(\{e_i \mid i <\omega\})$ is a dense linear subspace of $H$.

**Prop:** An infinite dimensional Hilbert space $H$ admits a countable orthogonal  basis iff it is separable. 

**Prop:** Let $H$ be a separable Hilbert space and let $(e_n)_{n<\omega}$ be an orthonormal basis. The map $\ell^2\to H: x = (x_n)_{n<\omega} \mapsto \sum_{n<\omega} x_n e_n$ is well-defined and defines a Hilbert space isometry. Deduce that $$x = \sum_{n<\omega} \langle x, e_n\rangle e_n, \qquad \|x\|^2 = \sum_{n<\omega} \langle x, e_n\rangle^2\qquad \text{for all }x\in H. $$