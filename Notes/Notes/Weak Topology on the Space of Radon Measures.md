---
tags:
  - ProbabilityTheory
  - MeasureTheory
  - Topology
  - FunctionalAnalysis
---
Subjects: [[Probability Theory]], [[Measure Theory]], [[Topology]], [[Functional Analysis]]
Links: [[Stone-Čech compactification]], [[Space of Continuous Functions that Vanish at Infinity]], [[Topological Dual Vector Space]], [[Measures on Hausdorff Spaces]], [[Vague Topology on the Space of Radon Measures]], [[Characteristic Function of Distribution]], [[Banach-Alaoglu Theorem]], [[Weak-Star Topology]]

Let $X$ be a Tychonoff space. We denote the Stone-Čech compactification of $X$ by $\beta X$. We see that there's an isometric isomorphism between $C_b(X, \Bbb F)$ and $C(\beta X,\Bbb F)$. We note that $C(\beta X, \Bbb F) = C_0(\beta X, \Bbb F) = C_b(\beta X, \Bbb F)$. Thus  $$C_b(X, \Bbb F)^* \cong C(\beta X, \Bbb F)^* \cong M(\beta X, \Bbb F),$$by the Riesz representation theorem, where $M(\beta X, \Bbb F)$ represents the set of  Radon measures on $\beta X$ with finite variation (they can be signed or complex depending on $\Bbb F$). 

Let us consider the set $M(X)$ to the set of Radon measures on $X$ with bounded variation. Let ${\iota:X \hookrightarrow \beta X}$  be the natural embedding of $X$ into $\beta X$. We see that if $\mu$ is a Radon measure on $X$, then $\iota_*\mu$ is a a Radon measure on $\beta X$. Additionally, we see that the mapping ${\iota_*: M(X, \Bbb F) \to M(\beta X, \Bbb F)}$ defined by $\iota_*(\mu) := \iota_* \mu$ is an isometric embedding. 

We can endow the space $M(\beta X, \Bbb F)$ with the weak$^*$-topology, and, in turn, give $M(X, \Bbb F)$ the subspace topology of this topological space. We call this topology on $M(X, \Bbb F)$ the *weak topology*. 

Let $(\mu_{\alpha})_{\alpha\in A}$ be a net of Radon measures with bounded variation on $X$ and let $\mu$ be a Radon measure with bounded variation on $X$. We say that $(\mu_{\alpha})_{\alpha\in A}$ *converges weakly* to $\mu$, denoted by $\mu_\alpha \stackrel{w}{\longrightarrow} \mu$ if for $f\in \mathcal C_b(X)$, we have$$\lim_{\alpha} \int f\, d\mu_\alpha= \int f\, d\mu. $$By the universal property of $\beta X$, this is topologically equivalent to saying that the push-forward net $(\iota_* \mu_\alpha)_{\alpha\in A}$ converges in the weak* topology of $M(\beta X, \Bbb F)$ to $\iota_*\mu$. Furthermore, let $P(X)$ denote the space of all Radon probability measures on $X$. If $\mu_\alpha\in P(X)$ for all $\alpha\in A$ and the weak limit $\mu$ also belongs to $P(X)$, we say that $(\mu_\alpha)_{\alpha\in A}$ *converges in distribution*, or *converges narrowly*, to $\mu$. 

Note that if $\mu\in P(X)$, then its total variation $\|\mu\| = \mu(X) = 1$. since $\iota_*$ is an isometric embedding, then image $\iota_*[P(X)]$ is a subset of the unit sphere of $M(\beta X, \Bbb F)$. In fact, because probability measures are positive $\iota_*[P(X)]$ is embedded into the intersection of the unit sphere and the positive cone of $M(\beta X, \Bbb F)$. 

We see that the space $M(X, \Bbb F)$ with the weak$^*$ topology is a Hausdorff space. 

**Lemma:** Let $\mu$ and $\nu$ be Radon measures on $X$ with bounded variation. If $$\int f\, d\mu = \int f\, d\nu $$for all $f\in \mathcal C_b(X, \Bbb F)$, then $\mu = \nu$. 

**Portmanteau Theorem:** Let $X$ be a metric space. Suppose that $\mu$ and $(\mu_n)_{n<\omega}$ are probability measures on $(X,\mathcal B(X))$. Then the following statements are equivalent.
- The sequence $(\mu_n)_{n<\omega}$ converges in distribution to $\mu$.
- Each bounded continuous function $f$ on $X$ satisfies $\int f\, d\mu = \lim_n \int f\, d\mu_n$.
- Each closed subset $F$ of $X$ satisfies $\limsup_n \mu_n(F) \le \mu(F)$.
- Each open subset $U$ of $X$ satisfies $\mu(U) \le\liminf_n\mu_n(U)$.
- Each Borel subset $B$ of $X$ whose boundary has measure $0$ under $\mu$ satisfies $\mu(B) = \lim_n \mu_n(B)$. 

**Th:** Let $X$ be a Tychonoff space and let $\mu$ be a Radon probability measure on $(X, \mathcal B(X))$ and $(\mu_\sigma)_{\sigma\in \Sigma}$ a net of Radon probability measures on $(X, \mathcal B(X))$. Then the following statements are equivalent.
- The net $(\mu_\sigma)_{\sigma\in \Sigma}$ converges in distribution to $\mu$.
- Each closed subset $F$ of $X$ satisfies $\limsup_\sigma \mu_\sigma(F) \le \mu(F)$.
- Each open subset $U$ of $X$ satisfies $\mu(U) \le\liminf_\sigma\mu_\sigma(U)$.
- Each Borel subset $B$ of $X$ whose boundary has measure $0$ under $\mu$ satisfies $\mu(B) = \lim_\sigma \mu_\sigma(B)$. 

**Def:** A collection $\mathscr C$ of Radon measures on $(X, \mathcal B(X))$ is called *uniformly tight* if for every positive $\varepsilon$ there is a compact set $K$ such that  $$\mu(X\setminus K) < \varepsilon $$holds for each $\mu\in \mathscr C$. In the special case that $\mathscr C$ is only composed of probability measures then the much more common way write it is, for every positive $\varepsilon$ there is a compact set $K$ such that  $$\mu(K) >1- \varepsilon $$for every $\mu\in\mathscr C$. 

**Th:** Let $X$ be a Polish space. Suppose that $(\mu_n)_{n<\omega}$ is a sequence of probability measures on $(X,\mathcal B(X))$ that converge in distribution to $\mu$, then $\{\mu_n\}_{n<\omega}\cup\{\mu\}$ is a uniformly tight family. 

**Def:** Suppose that $X$ is a metric space. The *Lévy-Prokhorov metric* $\pi: P(X) \times P(X) \to [0,\infty]$ is defined by setting the distance between two probability measures $\mu$ and $\nu$ to be$$\pi(\mu, \nu) := \inf \{\varepsilon>0\mid \mu(A) \le \nu(B(A, \varepsilon)) + \varepsilon \text{ and } \nu(A) \le\mu(B(A, \varepsilon)) + \varepsilon \text{ for all }A \in \mathcal B(X)\},$$where $B(A, \varepsilon)$, when $A$ is a subset of $X$, is defined as $$B(A, \varepsilon) := \bigcup_{x\in A} B(x, \varepsilon). $$We see that for probability measures clearly $\pi(\mu, \nu) \le 1$. 

**Prop:** Let $X$ be a metric space. Let $(\mu_n)_{n<\omega}$ be a sequence of probability measures on $(X, \mathcal B(X))$ that converge with the Lévy-Prokhorov metric to $\mu$ a probability measure on $(X, \mathcal B(X))$, then $(\mu_n)_{n<\omega}$ converges in distribution to $\mu$. 

**Prop:** Let $X$ be a separable metric space. Then convergence of measures in the Lévy-Prokhorov metric is equivalent to weak convergence of measures. Thus $\pi$ is a metrization of the topology of weak convergence on $P(X)$. 

$(*)$**Prokhorov's Theorem:** Let $X$ be a separable metric space, and let $\mathcal C \subseteq P(X)$ be a family of Radon probability measures on $(X, \mathcal B(X))$.
1. If $\mathcal C$ is **uniformly tight**, then $\mathcal C$ is **relatively compact** in the weak topology,i.e., every sequence in $\mathcal C$ has a weakly convergent subsequence whose limit is a probability measure in $P(X)$.
2. If $X$ is Polish, the converse also holds: if $\mathcal C$ is relatively compact in $P(X)$ with respect to the weak topology, then $\mathcal C$ is uniformly tight.

In the language of your Stone-Čech compactification setup, tightness prevents measure from "escaping to infinity" (i.e., leaking into $\beta X \setminus X$), which ensures that the limit measure in $M(\beta X)$ remains concentrated on $X$ itself.

# Probability Measures in $\Bbb R^n$
**Prop:** Suppose that $\mu$ and $(\mu_n)_{n<\omega}$ are probability measures on $(\Bbb R, \mathcal B(\Bbb R))$, with distribution functions $F$ and $(F_n)_{n<\omega}$. Then the following statements are equivalent.
- $(\mu_n)_{n<\omega}$ converges in distribution to $\mu$.
- $F(t) = \lim_{n\to\infty}F_n(t)$ holds at each $t$ at which $F$ is continuous.
- $F(t) = \lim_{n\to\infty}F_n(t)$ holds at each $t$ in some dense subset of $\Bbb R$. 

**Prop:** Suppose that $\mu$ is a probability measure on $(\Bbb R, \mathcal B(\Bbb R))$ and that $\phi$ is its characteristic function. Then for each $\varepsilon>0$ we have$$\mu\left(\left\{x\in \Bbb R\; \left\rvert \;|x| \ge \frac2\varepsilon\right.\right\}\right) \le \frac1\varepsilon\int_{-\varepsilon}^\varepsilon (1-\phi(t))\, dt.$$

**Prop:** Let $(\mu_n)_{n<\omega}$ be a uniformly tight sequence of probability measures on $(\Bbb R, \mathcal B(\Bbb R))$. Then $(\mu_n)_{n<\omega}$ has a subsequence that converges in distribution to some probability measure on $(\Bbb R, \mathcal B(\Bbb R))$. 

Meaning that uniform tightness is correlated to being compactness like properties. In particular, if the image of the $\{\mu_n \mid n<\omega\}$ is uniformly tight, then it is sequentially compact. 

**Prop:** Let $\mu$ and $(\mu_n)_{n<\omega}$ be probability measures on $(\Bbb R, \mathcal B(\Bbb R))$. Then the sequence of $(\mu_n)_{n<\omega}$ converges in distribution to $\mu$ if the sequence $(\phi_{\mu_n})_{n<\omega}$ converges pointwise to $\phi_\mu$.

**Central Limit Theorem:** Let $X_0, X_1, X_2, \dots$ be a sequence of independent identically distributed random variables, with common mean $\mu$ and variance $\sigma^2$, and for each $n<\omega$ let $S_n = X_0 + \dots+X_n$. Then the normalized sequence$$\frac{S_n-n\mu}{\sigma\sqrt n} $$converges in distribution to a normal distribution with mean $0$ and variance $1$. 

**Prop:** Suppose that $\mu$ and $\mu_0, \mu_1, \dots,$ are probability measures on $(\Bbb R, \mathcal B(\Bbb R))$, each of which is concentrated on the integers. Then the sequence $(\mu_n)_{n<\omega}$ converges in distribution to $\mu$ iff $\mu(\{k\}) =\lim_n \mu_n(\{k\})$ holds for each $k\in\Bbb Z$. 

**Prop:** Suppose that $(\mu_n)_{n<\omega}$ is a sequence of probability distributions on $(\Bbb R, \mathcal B(\Bbb R))$ whose characteristic functions $(\phi_{\mu_n})_{n<\omega}$ converge pointwise to some function $\phi:\Bbb R \to \Bbb C$. If $\phi$ is continuous at $0$, then there is a probability distribution $\mu$ on $(\Bbb R, \mathcal B(\Bbb R))$ such that $(\mu_n)_{n<\omega}$ converges to $\mu$ in distribution. 