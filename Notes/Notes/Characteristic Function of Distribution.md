---
tags:
  - ProbabilityTheory
---
Subjects: [[Probability Theory]]
Links: [[Probability Generating Function]], [[Moment Generating Function]], [[Convergence of Random Variables]], [[Pontryagin Duality]], [[Weak Topology on the Space of Radon Measures]]

If $X$ is an $\Bbb R^n$-valued random variable, then the characteristic function $of $X$, written $\phi_X$, is defined to be the characteristic function of the distribution $\Bbb P_X$ of $X$, and so $\phi_X(t) := \phi_{\Bbb P_X}(t) = \Bbb E[\exp(i\langle t, X\rangle)]$.

Then this transforms into $$\phi(t) = \Bbb E(\cos tX + i\sin tX)$$
and we have that $M$ is the moment generating function, $\phi(t) = M(it)$. 
Then $G$ be the probability generating function $G$, then $\phi(t) = G(e^{it})$. 

We see that the characteristic function is the [[Fourier Transform in R]] of the probability distribution.

**Prop:** Let $\mu$ be a probability measure on $(\Bbb R^n, \mathcal B (\Bbb R^n))$. Then
- $\phi_\mu(0) = 1$,
- $|\phi_\mu(t)|\le 1$ holds for each $t\in \Bbb R^n$, and
- $\phi_\mu$ is continuous on $\Bbb R^n$. 
- $\phi_\mu(-t) = \overline{\phi_\mu(t)}$. 

**Lemma:** Let $X$ be a real-valued random variable, let $a$ and $b$ be real constants, and define a random variable by $Y := aX + b$. Then $\phi_Y(t) = e^{itb} \phi_X(at)$ holds for all $t\in\Bbb R$. 

**Prop:** Let $\mu$ be a probability measure on $(\Bbb R, \mathcal B(R))$, and let $n$ be a positive integer such that $\mu$ has a finite $n$th normal moment, that is, such that $\int |x|^n\,d\mu(x)$ is finite. Then $\phi_\mu$ has $n$ continuous derivatives, which are given by $$\phi^{(k)}_\mu(t)= i^k\int x^k e^{itx}\, d\mu(x)  $$for $k = 1, 2,\dots, n$. When $t\to 0$, then $$\phi_\mu(t) = \sum_{k = 0}^{n-1}\frac{(it)^k}{k!} \Bbb E[X^k] + \frac{(it)^n}{n!}(\Bbb E[X^n] + o(1))$$

**Prop:** Suppose that $P$ is the normal distribution on $(\Bbb R, \mathcal B(\Bbb R))$ with mean $\mu$ and variance $\sigma^2$. Then $\phi_P(t) = e^{it\mu} e^{-\sigma^2t^2/2}$.

**Prop:** Let $\nu_1$ and $\nu_2$ be probability measures on $(\Bbb R^n, \mathcal B(\Bbb R^n))$, and let $\nu$ be their convolution. Then $\phi_\nu(t) = \phi_{\nu_1}(t) \phi_{\nu_2}(t)$ holds at each $t\in\Bbb R^n$. 

**Prop:** Let $\mu$ and $\nu$ be probability measures on $(\Bbb R^n, \mathcal B(\Bbb R^n))$. Then $\mu=\nu$ iff $\phi_\mu=\phi_\nu$. 

**Cor:** Let $X_1,\dots, X_d$ be real random variables, all defined on the same probability space, and let $X$ be the $\Bbb R^n$-valued random variable whose components are $X_1,\dots, X_d$. then the random variables $X_1,\dots, X_d$ are independent iff $\phi_X = \prod_k\phi_{X_k}(t_k)$ holds for each $t = (t_1,\dots, t_d)\in \Bbb R^d$. 

**Def:** A collection $\mathscr C$ of probability measures on $(\Bbb R^n, \mathcal B(\Bbb R^n))$ is called *uniformly tight* if for every positive $\varepsilon$ there is a compact set $K$ such that  $$\mu(K) >1-\varepsilon $$holds for each $\mu\in \mathscr C$.

**Prop:** Suppose that $\mu$ is a probability measure on $(\Bbb R, \mathcal B(\Bbb R))$ and that $\phi$ is its characteristic function. Then for each $\varepsilon>0$ we have$$\mu\left(\left\{x\in \Bbb R\; \left\rvert \;|x| \ge \frac2\varepsilon\right.\right\}\right) \le \frac1\varepsilon\int_{-\varepsilon}^\varepsilon (1-\phi(t))\, dt.$$

**Prop:** Let $(\mu_n)_{n<\omega}$ be a uniformly tight sequence of probability measures on $(\Bbb R, \mathcal B(\Bbb R))$. Then $(\mu_n)_{n<\omega}$ has a subsequence that converges in distribution to some probability measure on $(\Bbb R, \mathcal B(\Bbb R))$. 

Meaning that uniform tightness is correlated to being compactness like properties. In particular, if the image of the $\{\mu_n \mid n<\omega\}$ is uniformly tight, then it is sequentially compact. 

**Prop:** Let $\mu$ and $(\mu_n)_{n<\omega}$ be probability measures on $(\Bbb R, \mathcal B(\Bbb R))$. Then the sequence of $(\mu_n)_{n<\omega}$ converges in distribution to $\mu$ if the sequence $(\phi_{\mu_n})_{n<\omega}$ converges pointwise to $\phi_\mu$.

**Central Limit Theorem:** Let $X_0, X_1, X_2, \dots$ be a sequence of independent identically distributed random variables, with common mean $\mu$ and variance $\sigma^2$, and for each $n<\omega$ let $S_n = X_0 + \dots+X_n$. Then the normalized sequence$$\frac{S_n-n\mu}{\sigma/\sqrt n} $$converges in distribution to a normal distribution with mean $0$ and variance $1$. 

**Th:** Let $(X_n)_{n<\omega}$ be a sequence of independent random variables, let $\sum_n X_n$ be the corresponding infinite series, let $\mu_n$, $n <\omega$ be the distributions of the partial sums, and let $\phi_{\mu_n}$, $n<\omega$ be the corresponding characteristic functions. The following statements are equivalent.
- The series $\sum_n X_n$ converges almost everywhere.
- The series $\sum_n X_n$ converges in probability.
- The series $\sum_n X_n$ converges in distribution.
- The sequence of characteristic functions $(\phi_{\mu_n})_{n<\omega}$ has nonzero pointwise limit on a set of positive measure; that is, $\lim_n \phi_{\mu_n}(t)$ exists and is nonzero for all $t$ in some set of positive measure. 

### Lèvy Inversion Formula
Let $X$ be random variable with distribution $F(x)$, the with characteristic function $\phi(t)$. If $x < y,$ then $$\frac{1}{2}(F(y)+F(y-) )-\frac{1}{2}(F(x)+F(x-)) = \lim_{T\to \infty} \frac{1}{2\pi} \int_{-T}^T \frac{e^{-itx}-e^{-ity} }{it} \phi(t)\, dt$$
if $x$ and $y$ are continuity points then it turns into $$F(y) - F(x) = \lim_{T\to \infty} \frac{1}{2\pi} \int_{-T}^T \frac{e^{-itx}-e^{-ity} }{it} \phi(t)\, dt$$
#### Inversion for the absolutely continuous case
Let $X$ be absolutely continuous with a pdf $f(x)$, and characteristic function $\phi(t)$. Then $$f(x) = \frac{1}{2\pi }\int_{-\infty}^\infty e^{-itx} \phi(t)\, dt $$
**Continuity:** Let $X_1, \dots$ be sequence of random variables. Then $X_n \stackrel{d}{\longrightarrow} X$ iff $\phi_{X_n}(t) \to \phi_X(t)$. 