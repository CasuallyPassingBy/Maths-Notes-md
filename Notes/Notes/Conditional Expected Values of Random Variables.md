---
tags:
  - ProbabilityTheory
---
Subjects: [[Probability Theory]]
Links: [[Conditional Distribution Functions]], [[Expected Value of Random Variables]], [[Rings and Algebras of Sets]], [[Absolute Continuity of Measures]], [[Lebesgue Integral on Measure Spaces]]

# With Respect to a $\sigma$-algebra

**Def:** Let $(\Omega, {\mathscr A},\Bbb P)$ be a probability space and let $\mathscr B$ be a sub-$\sigma$-algebra of $\mathscr A$. Suppose that $X$ is real-valued random variable on $(\Omega, {\mathscr A}, \Bbb P)$ that has a finite expected value. A *conditional expectation of $X$ given $\mathscr B$* is the random variable that is $\mathscr B$-measurable, is integrable, and satisfies $$\int_B Y\, d\Bbb P = \int_B X\, d\Bbb P $$for each $B\in\mathscr B$. One generally writes $\Bbb E(X\mid \mathscr B)$ for a conditional expectation of $X$ given $\mathscr B$. When one needs to be precise, one sometimes calls an integrable $\mathscr B$-measurable function  $Y$ that satisfies $\int_B Y\, d\Bbb P = \int_B X\, d\Bbb P$ for all $B\in \mathscr B$ a *version* of the conditional expectation of $X$ given $\mathscr B$ or a version of $\Bbb E(X \mid {\mathscr B})$.

**Prop:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space, let $X$ be a random variable on $(\Omega, {\mathscr A}, \Bbb P)$ that has a finite expected value, and let $B$ be a sub-$\sigma$-algebra of $\mathscr A$. Then 
- $X$ has a conditional expectation given $\mathscr B$, and
- the conditional expectation of $X$ given $\mathscr B$ is unique, in the sense that if $Y_1$ and $Y_2$ are versions of $\Bbb E(X \mid {\mathscr B})$, then $Y_1 = Y_2$ almost surely.

The main driver on the proof is the [[Absolute Continuity of Measures|Radon-Nikodym Theorem]]. 

Let $X$ have finite expected value, and $A$ and $B$ be events such that $0 <\Bbb P(A)< 1$. Then:
- $\Bbb E(X \mid \{\varnothing, \Omega\}) = \Bbb E[X]$
- $\Bbb E(1_A \mid \{\varnothing, \Omega\}) = \Bbb P(A)$
- $\Bbb E(1_A \mid \{\varnothing,B, \Omega \setminus B ,\Omega\}) = \Bbb P(A\mid B)\cdot 1_B + \Bbb P(A\mid \Omega\setminus B) \cdot 1_{\Omega\setminus B}$ 

We can generalise this last result as:
Let $B_1, \dots, B_n$ a partition of $\Omega$ and each of the elements has a strictly positive probability. Then for any event $A$, it satisfies $$\Bbb E(1_A \mid \sigma(\{B_1, \dots, B_n \})) = \sum_{i = 1}^n \Bbb P(A \mid B_i)\cdot 1_{B_i} $$

**Prop:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space, let $\mathscr B$ and ${\mathscr B}_0$ be sub-$\sigma$-algebras of $\mathscr A$, and let $X$ and $Y$ be random variables on $(\Omega, {\mathscr A}, \Bbb P)$ that have finite expected values. Then the following statements are true. 
- If $a$ and $b$ are constants, then $\Bbb E(aX+bY \mid {\mathscr B}) = a\Bbb E(X\mid {\mathscr B})+ b\Bbb E(Y \mid {\mathscr B})$ almost surely.
- If $X\le Y$, then $\Bbb E(X\mid {\mathscr B}) \le \Bbb E(Y \mid {\mathscr B})$ almost surely.
- $\|E(X \mid {\mathscr B})\|_1 \le \|X\|_1$. 
- If $X$ is $\mathscr B$-measurable, then $\Bbb E(X \mid {\mathscr B}) = X$ almost surely, in particular, if $c$ is a constant, then $\Bbb E(c\mid {\mathscr B}) = c$ almost surely.
- If ${\mathscr B}_0\subseteq \mathscr B$, then $$\Bbb E(X \mid {\mathscr B}_0) = \Bbb E(\Bbb E(X \mid {\mathscr B})\mid {\mathscr B}_0) $$almost surely.
- If $\mathscr B$ and $X$ are independent, if ${\mathscr B}$ and $\sigma(X)$ are indpendent, then $\Bbb E(X \mid {\mathscr B})$ is almost surely equal to the constant $\Bbb E[X]$.
- if $X$ is bounded and $\mathscr B$-measurable, then $\Bbb E(XY\mid {\mathscr B}) = X \Bbb E(Y \mid {\mathscr B})$ almost surely. 


**Monotone and Dominated Convergence Theorems of Conditional Expectations:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space, let $\mathscr B$ be a sub-$\sigma$-algebra of $\mathscr A$, and let $(X_n)_{n<\omega}$ be a sequence of random variables with finite expected values such that $\lim_{n}X_n$ exists  almost surely. The following statements are true.
- If $(X_n)_{n<\omega}$ is increasing and $\lim_n \Bbb E[X_n]$ exists, then $\lim_n X_n$ has a finite expected value and $\Bbb E(\lim_n  X_n \mid {\mathscr B}) = \lim_n \Bbb E(X_n \mid {\mathscr B})$ almost surely.
- There exists a random variable $Y$ with finite expected value such that each $X_n$ satisfies $|X_n| \le Y$ almost surely, then hen $\lim_n X_n$ has a finite expected value and $\Bbb E(\lim_n  X_n \mid {\mathscr B}) = \lim_n \Bbb E(X_n \mid {\mathscr B})$ almost surely.

## Conditional Variance

Let $X$ with a second moment that is finite, and $\mathscr G$ be a sub-$\sigma$-algebra of $\mathscr F$. The conditional variance of $X$ given $\mathscr G$, denoted as $\text{Var}(X \mid \mathscr G)$, it is defined as the random variable
$$\text{Var}(X \mid \mathscr G) = \Bbb E[(X - \Bbb E(X \mid \mathscr G))^2 \mid \mathscr G] $$
**Prop:** Let $X$ and $Y$ be random variables with finite variance, and $c$ be a constant. Then:
- $\text{Var}(X \mid \mathscr G) \ge 0$
- $\text{Var}(c \mid \mathscr G) = 0$
- $\text{Var}(cX \mid \mathscr G) = c^2 \text{Var}(X \mid \mathscr G)$
- $\text{Var}(X+c \mid \mathscr G) = \text{Var}(X \mid \mathscr G)$ 
- In general $\text{Var}(X+Y \mid \mathscr G)\ne \text{Var}(X \mid \mathscr G)+\text{Var}(Y \mid \mathscr G)$
- $\text{Var}(X \mid \mathscr G) = \Bbb E(X^2 \mid \mathscr G) - E^2(X \mid \mathscr G)$
- $\text{Var}(X ) = \Bbb E[\text{Var}(X \mid \mathscr G)]+ \text{Var}(\Bbb E[X \mid \mathscr G])$  

# With Respect to Random Variables

Let $(X, Y)$ be a random vector with a distribution function $F_{X, Y}(x, y)$ and let $y$ be a value such that $f_Y(y)\ne 0$. If $X$ has finite expected value, then we define
$$
\Bbb E[X\mid Y =y] = \int_\Bbb R x \, dF_{X\mid Y}(x\mid y)
$$


Let $(X, Y)$ be a continuous random vector with a density function $f_{X,Y} (x, y)$ and let $y$ be such that $f_Y(y)\ne 0$. The conditional expected value of $X$ given $Y=y$, is the expected value of the conditional density function $f_{X\mid Y}(x\mid y)$, when it exits, i.e.
$$
\Bbb E[X\mid Y= y] = \int_{\Bbb R}xf_{X\mid Y}(x\mid y)\, dx
$$
We can see that 
$$
\Bbb E[X] = \int_{\Bbb R} \Bbb E[X\mid Y=y] f_Y(y)\, dy
$$
and similarly for the discrete being 
$$
	\Bbb E[X\mid Y= y] = \sum_{x}xf_{X\mid Y}(x\mid y)
$$
and 
$$
\Bbb E[X] = \sum_{y} \Bbb E[X\mid Y=y] f_Y(y)
$$