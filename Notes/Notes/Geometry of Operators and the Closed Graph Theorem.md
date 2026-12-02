---
tags:
  - FunctionalAnalysis
aliases:
  - Open Mapping Theorem
  - Closed Graph Theorem
---
Subjects: [[Functional Analysis]]
Links: [[Bounded Linear Operators]], [[Normed Vector Spaces]], [[Complete Metric Spaces]], [[The Principle of Uniform Boundedness and Banach-Steinhaus]]

**Def:** Let $p$ be a real valued function on a vector space $X$. Then $p$ is *positive-homogeneous* if $p(tx) = tp(x)$ whenever $t>0$ and $x\in x$ and is *(finitely) subadditive* if $p(x+y) \le p(x) + p(y)$ whenever $x, y\in X$. If $p$ has both properties, then it is said to be a sublinear *functional*.

**Def:** A *seminorm* or *prenorm* on a vector space $X$ is real valued function $p:X \to \Bbb R$ such that the following conditions are satisfies by all $x, y \in X$ and $\alpha \in \Bbb F$.
- $p(\alpha x) = |\alpha| p(x).$
- $p(x+y) \le p(x) + p(y)$.
From this definition we get that $p(0) = 0$ and $p(x) \ge 0$ for all $x\in X$.

**Def:** A function $f: X \to \Bbb R^{\ge 0}$ is *countably subadditive* if $f(\sum x_n) \le \sum f(x_n)$ for every convergent series $\sum x_n$ in $X$.

**Zabreĭko's Lemma**: Every countable subadditive seminorm on a Banach space is continuous.

**Lemma:** Let $X$ and $Y$ be Banach spaces and let $A: X\to Y$ be a surjective bounded linear operator. Then there exists a constant $\delta>0$ such that $$\{y\in Y \mid \|y\|_y<\delta\} \subseteq \text{cl}_Y(\{Ax\mid x\in X, \|x\|_X <1\}). $$
**Lemma:** Let $X$ and $Y$ be Banach spaces and let $A: X\to Y$ be a surjective bounded linear operator. If $\delta>0$ satisfies $$\{y\in Y \mid \|y\|_y<\delta\} \subseteq \text{cl}_Y(\{Ax\mid x\in X, \|x\|_X <1\}, $$then $$\{y\in Y \mid \|y\|_y<\delta\} \subseteq \{Ax\mid x\in X, \|x\|_X <1\}.  $$

**Open Mapping Theorem:** Let $X$ and $Y$ be Banach spaces and let $A: X\to Y$ be a surjective bounded linear operator. Then $A$ is open.

**Cor:** Let $X$ and $Y$ be Banach spaces and let $A: X\to Y$ be a surjective bounded linear operator and let $\delta>0$ be the constant that satisfies $$\{y\in Y \mid \|y\|_y<\delta\} \subseteq \text{cl}_Y(\{Ax\mid x\in X, \|x\|_X <1\}).  $$Then $$\inf_{x\in A^{-1}\{y\}}\|x\|_X \le \delta^{-1}\|y\|_Y \quad \text{for all }y\in Y. $$
**Th:** Let $X$ and $Y$ be Banach spaces and let $A:X \to Y$ be bijective bounded linear operator. Then the inverse operator is $A^{-1}:Y \to X$ is bounded.

**Cor:** Let $X$ be a Banach space and let $X_1$ and $X_2$ be two closed linear subspaces such that $X = X_1\oplus X_2$. Then there exists a constant $c\ge 0$ such that $$\|x_1\| + \|x_2\| \le c \|x_1+x_2\| $$for all $x_1\in X_1$ and $x_2\in X_2$.

**Def:** Two norms on the same vector space are equivalent if they induce the same topology.

**Cor:** Suppose $\|\cdot \|_1$ and $\|\cdot \|_2$ are two Banach norms on a vector space $X$ and that the identity from $(X, \|\cdot \|_1)$ to $(X,\|\cdot \|_2)$ is continuous, then the two norms are equivalent.

**Def:** Let $X$ and $Y$ be Banach spaces, let $\text{dom}(A) \subseteq X$ be a linear subspace, and let $A: \text{dom}(A) \to Y$ be a linear operator. The operator $A$ is called *closed* if its graph $$\Gamma(A) := \{(x, Ax) \in X \times Y\mid x \in \text{dom}(A)\} $$is a closed linear subspace of $X\times Y$. 

Explicitly, this means that if $(x_n)_{n<\omega}$ is a sequence in the domain of $A$ such that $x_n$ converges to a vector $x\in X$ then $Ax_n$ converges to a vector $y\in Y$, then $x\in \text{dom}(A)$ and $y = Ax$. The *graph norm of $A$* on the linear subspace $\text{dom}(A)\subseteq X$ is the norm function $\text{dom}(A) \to [0,\infty): x\mapsto \|x\|_A$ defined by  $$\|x\|_A := \|x\|_X + \|Ax\|_Y $$for $x\in \text{dom}(A)$, which we can think that it is just the product norm of $X\times Y$ applied to the subspace $\Gamma(A)$. 

**Prop:** Let $X$ and $Y$ be Banach spaces and let $A: \text{dom}(A) \to Y$ be a linear operator, defined on a linear subspace $\text{dom}(A)\subseteq X$. The graph of $A$, $\Gamma(A)$, is a closed subspace of $X\times Y$ iff $\text{dom}(A)$ is a Banach space with respect to a graph norm. 

**The Closed Graph Theorem:** Let $T$ be a linear operator from a Banach space $X$ into a Banach space $Y$. Suppose that whenever a sequence $(x_n)_{n <\omega}$ in $X$ converges to some $x\in X$ and $(Tx_n)_{n<\omega}$ converges to some $y\in Y$, it follows that $Tx = y$. Then $T$ is bounded. Meaning that, if the set $\{(x, T(x)) \mid x\in X\}\subseteq X\times Y$ is a closed subset, then $T$ is bounded.

**Douglas Factorization Theorem:** Let $X, Y$ and $Z$ be Banach spaces and let $A: X\to Y$ and $B:Z \to Y$ be bounded linear operators. Assume $A$ is injective. Then the following are equivalent.
- $\text{Im}(B) \subseteq \text{Im}(A)$.
- There exists a bounded linear operator $T:Z \to X$ such that $AT =B$. 

**Def:** Let $A$ be an absorbing subset of a vector space $X$. For each $x\in X$, let $p_A(x) :=\inf\{t > 0\mid t >0 \land x\in tA\}$. Then $p_A$ is the *Minkowski functional* or *gauge functional* of $A$.

**Prop:** Suppose that $X$ is a vector space.
- Let $p_A$ be the Minkowski functional of an absorbing subset $A$ of $X$.
	- The function $p_A$ is finite-valued, nonnegative, and positive-homogeneous, and $A\subseteq \{x\in X \mid p_A(x) \le 1\}$.
	- If $A$ is convex set, then $p_A$ is a sublinear function on $X$, and $\{x\in X \mid p_A(x) <1\} \subseteq A.$ 
	- If $A$ is both convex and balanced, then $p_A$ is a seminorm on $X$.
- Let $p$ be a non-negative-real-valued positive-homogeneous function on $X$ and let $A_p:= \{x\in X \mid p(x) <1\}$.
	- The set $A_p$ is absorbing, and $p$ is the Minkowski functional on $A_p$.
	- If $p$ is a sublinear fucntional, then $A_p$ is a convex set.
	- If $p$ is a seminorm, then $A_p$ is both convex and balanced.