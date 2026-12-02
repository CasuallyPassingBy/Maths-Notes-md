---
tags:
  - StochasticProcesses
---
Subjects: [[Stochastic Processes]]
Links: [[Rings and Algebras of Sets]], [[Probability Measure]], [[Definitions for Stochastic Processes]], [[Conditional Expected Values of Random Variables]]

**Def:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space. A *filtration* is a sequence $\{\mathscr F_n\}_{n<\omega}$ of sub-$\sigma$-algebras of $\mathscr A$ that is increasing, in the sense that ${\mathscr F}_n\subseteq{\mathscr F}_{n+1}$ holds for each $n<\omega$. A discrete-time stochastic process $\{X_n\}_{n<\omega}$ is *adapted* to the filtration $\{{\mathscr F}_n\}_{n<\omega}$ if $X_n$ is ${\mathscr F}_n$-measurable for each $n<\omega$. 

Note that the sequence $\{X_n\}_{n<\omega}$ is adapted to the filtration $\{{\mathscr F}_n\}_{n<\omega}$ iff $\sigma(X_0, \dots, X_n) \subseteq {\mathscr F}_n$ holds for each $n<\omega$.

**Def:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space. A _filtration_ is a sequence $\{\mathscr F_n\}_{n<\omega}$ of sub-$\sigma$-algebras of $\mathscr A$ that is increasing, in the sense that ${\mathscr F}_n\subseteq{\mathscr F}_{n+1}$ holds for each $n<\omega$. We denote by $\mathscr F_\infty$ the smallest sub-$\sigma$-algebra containing all $\mathscr F_n$, given by $\mathscr F_\infty := \sigma\left(\bigcup_{n<\omega} \mathscr F_n\right)$. A discrete-time stochastic process $\{X_n\}_{n<\omega}$ is _adapted_ to the filtration $\{{\mathscr F}_n\}_{n<\omega}$ if $X_n$ is ${\mathscr F}_n$-measurable for each $n<\omega$.

**Prop:** Suppose that $(\Omega, {\mathscr A}, \Bbb P)$ is a probability space and that $\{\mathscr F_n\}_{n<\omega}$ is a filtration on $(\Omega, {\mathscr A},\Bbb P)$.
- If $\tau_1$ and $\tau_2$ are stopping times and $n<\omega$, then then $\tau_1 +n$, $\tau_1+\tau_2$, $\tau_1\vee\tau_2$ and $\tau_1\wedge\tau_2$ are stopping times.
- If $(\tau_n)_{n<\omega}$ is a sequence of stopping times, then $\inf_n \tau_n$, $\sup_n\tau_n$, $\liminf_n \tau_n$, and $\limsup_n\tau_n.$

**Def:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space, let $\{\mathscr F_n\}_{n<\omega}$ be a filtration on $(\Omega, {\mathscr A}, \Bbb P)$, and let $\tau$ be a stopping time. We define $\mathscr F_\tau$ to be the set of all sets $A$ in $\sigma(\bigcup_n\mathscr F_n)$ such that $A \cap \{\tau\le n\}\in \mathscr F_n$ holds for each $n<\omega$. The following statements are true.
- $\mathscr F_\tau$ is a sub-$\sigma$-algebra of $\mathscr A$.
- A set $A$ belongs to $\mathscr F_\tau$ iff it satisfies $A\cap \{\tau = n\}\in\mathscr F_n$ for each $n<\omega$, along with $A\cap \{\tau = \infty\}\in\sigma(\bigcup_n\mathscr F_n)$.

**Strong Markov Property:** suppose that $(X_n)_{n=1}^\infty$ be a sequence of independent identically distributed random variables on $(\Omega, {\mathscr A},\Bbb P)$. We define a filtration $\{\mathscr F_n\}_{n<\omega}$ by $\mathscr F_n := \{\varnothing,\Omega\}$, and $\mathscr F_n := \sigma(X_1,\dots, X_n)$ for $n\in\Bbb N^+$. Suppose that $\tau$ is a stopping time such that $\Bbb P(\tau <\infty) = 1$. We define a sequence $(Y_n)_{n = 1}^\infty$ of random variables by $$Y_n(\omega) := 
\begin{cases}
X_{\tau+n} (\omega) &\text{if }\tau(\omega)<\infty, \\ 
0  & \text{if }\tau(\infty) =\infty
\end{cases} $$The following statements are true.
- The random variables $(Y_n)$ are independent and identically distributed with the same distributions as the $X_n$'s.

**Def:** Suppose that $(\Omega, {\mathscr A}, \Bbb P)$ is a probability space, that $\{\mathscr F_n\}_{n<\omega}$ is a filtration on $(\Omega, {\mathscr A}, \Bbb P)$, and that $\{X_n\}_{n<\omega}$ is a discrete-time process on $(\Omega, \mathscr A, \Bbb P)$. Then $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$, or simply $\{X_n\}_{n<\omega}$ is a *martingale* if
- $\{X_n\}_{n<\omega}$ is adapted to $\{\mathscr F_n\}_{n<\omega}$,
- each $X_n$ has a finite expected value, and
- for each $n<\omega$ we have $X_n = \Bbb E(X_{n+1} \mid \mathscr F_n)$ almost surely.

Sometimes we will say that $\{X_n\}_{n<\omega}$ is a martingale *relative to* $\{\mathscr F_n\}_{n<\omega}$. If we change our last condition with $$ \text{for each $n<\omega$ we have } X_n \le \Bbb E(X_{n+1} \mid \mathscr F_n) \text{ almost surely}  $$or with $$ \text{for each $n<\omega$ we have } X_n \ge \Bbb E(X_{n+1} \mid \mathscr F_n) \text{ almost surely},$$then $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ or $\{X_n\}_{n<\omega}$ is a *submartingale* or *supermartingale*. 

Note that we can verify the last condition in the definition of a martingale by checking that $\int_B X_n \, d\Bbb P = \int_B X_{n+1}\, d\Bbb P$ holds for each $n<\omega$ and each $B\in \mathscr F_n$. Similar remarks apply to submartingales and supermartingales. 

**Obs:** If $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ is a submartingale, then it is submartingale relative to $\{\sigma(X_0, \dots, X_n)\}_{n<\omega}$. 

**Prop:** If $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ is a submartingale, and $\tau$ is a stopping time, then $(\{X_{\tau\wedge n}\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ is also a submartingale.

**Lemma:** Suppose that $\{\mathscr F_n\}_{n<\omega}$ is a filtration on the probability space $(\Omega, {\mathscr A}, \Bbb P)$ and that $\{X_n\}_{n<\omega}$ and $\{Y_n\}_{n<\omega}$ are submartingales on $\Omega$ relative to $\{\mathscr F_n\}_{n<\omega}$. Then $\{X_n \vee Y_n \}_{n<\omega}$ is a submartingale relative to $\{\mathscr F_n\}_{n<\omega}$. 

**Def:** Let $(\Omega, \mathscr A, \Bbb P)$ be a probability space and let $\{\mathscr F_n\}_{n<\omega}$ be a filtration on $(\Omega, \mathscr A, \Bbb P)$. A discrete-time stochastic process $\{H_n\}_{n<\omega}$ (with $n\in\Bbb N^+$) is said to be _predictable_ (or _previsible_) relative to the filtration $\{\mathscr F_n\}_{n<\omega}$ if $H_n$ is $\mathscr F_{n-1}$-measurable for each $n\in\Bbb N^+$, with $H_0$ being $\mathscr F_0$-measurable (or a constant).

Note that a sequence $\{H_n\}_{n<\omega}$ is predictable iff the value of $H_n$ is completely determined by the information available up to time $n-1$.

**Prop:** Suppose that $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ is a submartingale on the probability space $(\Omega, {\mathscr A}, \Bbb P)$ and that $\{\varepsilon_n\}_{n<\omega}$ is a predictable sequence relative to $\{\mathscr F_n\}_{n<\omega}$ taking values in $\{0, 1\}$. Then the sequence $\{Y_n\}_{n<\omega}$ defined by
- $Y_0 = X_0$, and
- $Y_n = Y_{n-1}+\varepsilon_n(X_n- X_{n-1})$ for $n\in\Bbb N^+$
is a submartingale, and $\Bbb E[Y_n] \le \Bbb E[X_n]$ holds for each $n<\omega$.

**Def:** A sequence $(x_n)_{n<\omega}$ of real numbers is said to have an *upcrossing* on the interval $[a,b]$ as $n$ increases from $p$ to $q$ if $x_p \le a, x_n< b$ for $n$ satisfying $p < n <q$, and $x_q \ge b$. 

Suppose that $(\Omega, {\mathscr A}, \Bbb P)$ is a probability space, that $\{\mathscr F_n\}_{n<\omega}$ is a filtration on $(\Omega, {\mathscr A}, \Bbb P)$, and that $(X_n)_{n<\omega}$ is a sequence of random variables adapted to $\{\mathscr F_n\}_{n<\omega}$. Let $a$ and $b$ be real numbers such that $a< b$. Our immediate goal is to count the upcrossings on the interval $[a,b]$ made by these random variables, and for this we use sequences $(\sigma_n)_{n\in\Bbb N^+}$ and $(\tau_n)_{n\in\Bbb N^+}$ of stopping times defined as follows. We define $\sigma_1$ by $$\sigma_1(\omega) := \inf \{i<\omega \mid X_i(\omega) \le a\}, $$and then we continue inductively, and defining $\sigma_n$, $n \ge 2$, and $\tau_n$, $n \ge 1$, by  $$\tau_n(\omega) := \inf\{i <\omega \mid i > \sigma_n(\omega) \land X_i(\omega) \ge b\}$$and $$\sigma_n(\omega) := \inf \{i<\omega \mid i > \tau_{n-1}(\omega) \land X_i(\omega) \le a\} .$$
The finite sequence $(X_i(\omega))_{i <n+1}$ contains $k$ or more upcrossings of $[a,b]$ iff $\tau_k(\omega) \le n$. Thus, if we define functions $U_n^{[a,b]}: \Omega\to \Bbb R$ by letting $U_n^{[a,b]}(\omega)$ be the number of upcrossings of $[a,b]$ in the sequence $(X_n(\omega))_{i<n+1}$, then $\{U_n^{[a,b]}\ge k \} = \{\tau_k\le n\}$; since each $\tau_k$ is a stopping time, it follows that $U_n^{[a, b]}$ is $\mathscr F_n$-measurable.

**The upcrossing inequality:** Let $(\Omega, \mathscr A, \Bbb P)$ be a probability space and let $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ be a submartingale on $(\Omega, \mathscr A, \Bbb P)$. If $a$ and $b$ are real numbers such that $a< b$, then for each $n<\omega$ the number $U^{[a,b]}_n$ of upcrossings of $[a,b]$ by $(X_n)_{n<\omega}$ satisfies $$\Bbb E\left(U^{[a,b]}_n\right) \le \dfrac{\Bbb E\left((X_n-a)^+\right)}{b-a}.$$
**Doob's Martingale Convergence Theorem:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space, and let $(\{X_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ be a submartingale on $(\Omega, {\mathscr A}, \Bbb P)$ such that $\sup_{n} \Bbb E[X_n^+] <\infty$. Then the limit $\lim_nX_n$ exists almost surely and $\Bbb E[|\lim_n X_n |] <\infty$.

**Prop:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space, let $X$ be an integrable random variable on $\Omega$, let $\{\mathscr F_n\}_{n<\omega}$ be a filtration on $(\Omega, {\mathscr A}, \Bbb P)$. Then the martingale $\{X_n\}_{n<\omega}$ defined by $X_n = \Bbb E(X \mid \mathscr F_n)$ converges almost surely and in mean to $\Bbb E(X \mid \mathscr F_\infty)$.

**Lemma:** Suppose that $(a_n)_{n<\omega}$ is a sequence or real numbers such that the sequence $(e^{ia_nt})_{n<\omega}$ is convergence for all $t$ in some Lebesgue measurable set of positive measure. Then we see that $(a_n)_{n<\omega}$ is convergent. 

**Prop:** Suppose that $(X_n)_{n<\omega}$ is a sequence of independent random variables on some probability space. For each $n$ define $\mathscr F_n := \sigma(X_0,\dots, X_n)$ and $S_n := X_0 + \dots + X_n$. Suppose that $t$ is real number such that $\lim_{n} \Bbb E(\exp(itS_n))$ exists and it not equal to $0$. For each $Y_n = \exp(itS_n)/\Bbb E[\exp(itS_n)]$. Then, $(\{Y_n\}_{n<\omega}, \{\mathscr F_n\}_{n<\omega})$ is a martingale, and the sequence $(\exp(itS_n))_{n<\omega}$ is almost surely convergent. 

**Th:** Let $(X_n)_{n<\omega}$ be a sequence of independent random variables, let $\sum_n X_n$ be the corresponding infinite series, let $\mu_n$, $n <\omega$ be the distributions of the partial sums, and let $\phi_{\mu_n}$, $n<\omega$ be the corresponding characteristic functions. The following statements are equivalent.
- The series $\sum_n X_n$ converges almost everywhere.
- The series $\sum_n X_n$ converges in probability.
- The series $\sum_n X_n$ converges in distribution.
- The sequence of characteristic functions $(\phi_{\mu_n})_{n<\omega}$ has nonzero pointwise limit on a set of positive measure; that is, $\lim_n \phi_{\mu_n}(t)$ exists and is nonzero for all $t$ in some set of positive measure. 

**Def:** Let $(\Omega, {\mathscr A}, \Bbb P)$ be a probability space. We consider sequences $(X_n)$ and $(\mathscr F_n)$ that are indexed by the *negative integers*. The pair $(\set{X_n}, \set{\mathscr F_n})$ is called a *reverse martingale* if
- each $\mathscr F_n$ is a sub-$\sigma$-algebra of $\mathscr A$,
- $\mathscr F_m \subseteq \mathscr F_n$ holds whenever $m \le n$,
- each $X_n$ is measurable with respect to the corresponding $\mathscr F_n$ and has a finite expected value, and
- $X_{n-1} = \Bbb E(X_n \mid \mathscr F_{n-1})$ holds for each $n \in \Bbb Z^-$. 

**Prop:** If $(\set{X_n}, \set{\mathscr F_n})$ is a reverse martingale, then there is a function $X_{-\infty}$ such that $X_{-\infty} = \lim_{n\to-\infty} X_n$ holds almost surely and in mean. Furthermore, $X_{-\infty} = \Bbb E(X_{-1}\mid \bigcap_n \mathscr F_n)$ 