---
tags:
  - ProbabilityTheory
---
Subjects: [[Probability Theory]]
Links: [[Random Variables]], [[Lp spaces]], [[Convergence of Measurable Functions]], [[Lebesgue Integral on Measure Spaces]], [[Discrete Martingales]], [[Weak Topology on the Space of Radon Measures]]

Let $X_1, X_2, \dots, X_n, \dots$ be a sequence of random variables. 
# Types of Convergence

### Pointwise Convergence

It is the absolute simplest. Let $X_n$ be the sequence of random variables, we say that it *converges pointwise* if for all $\omega \in \Omega$, $$\lim_{n \to \infty} X_n(\omega) = X(\omega)$$
We can denote it as $X_n \to X$, or if we want to specify, $X_n \stackrel{\Bbb P}{\longrightarrow}X$. 
## Almost Sure Convergence
The sequence of random variables $X_n$, converges *converges almost surely* to $X$ if $$\Bbb P(\{\omega \in \Omega \mid \lim_{n \to \infty} X_n(\omega) = X(\omega)\} = 1$$or $$\Bbb P\left(\lim_{n\to \infty} X_n = X\right) = 1$$We can denote is as $X_n \stackrel{a.s.} {\longrightarrow} X$, or $\lim\limits_{n \to \infty} X_n = X\; a.s.$ 

## Convergence in Probability
The sequence of random variables $X_n$ converges to $X$ in *probability* if for every $\varepsilon> 0$, $$\Bbb P(\{\omega\in \Omega \mid |X_n(\omega) - X(\omega)|>\varepsilon\})=0 $$
We can denote this kind of convergence by $X_n \stackrel{\Bbb P}{\longrightarrow}X$, omitting $\omega$. The condition is $$\Bbb P(\lim_{n \to \infty} |X_n-X| > \varepsilon) = 0 .$$
## Convergence in Mean
The sequence of random variables $X_n$ converges to $X$ in *mean* if $$\lim_{n \to \infty} E|X_n - X| = 0$$
This type of convergence is also called $L^1$ *convergence* and it's denoted as $X_n \stackrel{L^1}{\longrightarrow}X$

## Convergence in Mean Squared
The sequence of random variables $X_n$ converges to $X$ in *mean squared* if $$\lim_{n \to \infty} E|X_n - X|^2 = 0$$
This type of convergence is also called $L^2$ *convergence* and it's denoted as $X_n \stackrel{L^2}{\longrightarrow}X$


## Convergence in $L^p$
The sequence of random variables $X_n$ converges to $X$ in $L^p$ if $$\lim_{n \to \infty} E|X_n - X|^p = 0$$This type of convergence is also called $L^p$ *convergence* and it's denoted as $X_n \stackrel{L^p}{\longrightarrow}X.$

## Convergence in Distribution or Weak Convergence

The sequence of random variables $X_n$ converges to $X$ in *distribution* if for all $x$ where the function $F_X$ is continuous. it satisfies that $$\lim_{n \to \infty} F_{X_n}(x) = F_X(x)$$Where $F_{X_n}$ is the cdf of $X_n$, and $F_X$ being the cdf $X$. We denote denote it as $X_n \stackrel{d}{\longrightarrow}X$, $X_n \stackrel{\mathcal D}{\longrightarrow} X$, or lastly $F_{X_n} \stackrel{d}{\longrightarrow}F_X$. This type of convergence is also known as *weak convergence* since it less restrictive than the others. 

# Relations between types of convergence
- Almost sure convergence $\implies$ Convergence in probability.
- Convergence in probability $\centernot\implies$ Almost sure convergence (in general).
- Almost sure convergence $\centernot\implies$ Almost sure convergence in $L^1$ (in general).
- Convergence in $L^2$ $\implies$ Convergence in $L^1$.
- Convergence in $L^1$ $\implies$ Convergence in probability.
- Convergence in probability $\implies$ Convergence in distribution.

**Th:** Let $(X_n)_{n<\omega}$ be a sequence of independent random variables, let $\sum_n X_n$ be the corresponding infinite series, let $\mu_n$, $n <\omega$ be the distributions of the partial sums, and let $\phi_{\mu_n}$, $n<\omega$ be the corresponding characteristic functions. The following statements are equivalent.
- The series $\sum_n X_n$ converges almost surely.
- The series $\sum_n X_n$ converges in probability.
- The series $\sum_n X_n$ converges in distribution.
- The sequence of characteristic functions $(\phi_{\mu_n})_{n<\omega}$ has nonzero pointwise limit on a set of positive measure; that is, $\lim_n \phi_{\mu_n}(t)$ exists and is nonzero for all $t$ in some set of positive measure. 

# Important Theorems

### Monotone Convergence Theorem
Let $0 \le X_1 \le X_2 \le \cdots$ be an increasing sequence of random variables that converges almost surely to $X$. Then $$\lim_{n \to \infty} \Bbb E[X_n] = \Bbb E[X] $$
### Dominated Convergence Theorem
Let $X_1, X_2, \dots$ be a sequence of random variables, and a random variable $Y$, that $|X_n| \le Y$ , for all $n \in \Bbb N^+$. If $\lim\limits_{n \to \infty} X_n = X\; a.s.$ then $X$ and $X_n$ are integrable and $$\lim_{n \to \infty} \Bbb E[X_n] = \Bbb E[X] $$
### Fatou's Lemma
Let $X_1, X_2, \dots$ be a sequence of non negative random variables, then $$\Bbb E\left[\liminf_{n \to \infty} X_n\right] \le \liminf_{n\to\infty} \Bbb E[X_n].  $$