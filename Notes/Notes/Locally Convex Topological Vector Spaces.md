---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Topological Vector Spaces]]

**Def:** A [[Topological Vector Spaces|topological vector space]] $X$ is called *locally convex* if, for every open set $U\subseteq X$ and every $x\in U$, there's an open set $V\subseteq X$ such that $$x\in V\subseteq U, \qquad V\text{ is convex}.$$
**Example:**
- A normed vector space $(X, \|\cdot\|)$ is topological vector space with the topology induced by the norm. This is sometimes called the *strong topology* or the *norm topology* to distinguish it from weaker topologies.
- The space $X:= \mathcal C^\infty(\Omega)$ of smooth functions on a subset $\Omega\subseteq \Bbb R^n$ is a locally convex Hausdorff topological vector space. The topology is given by uniform convergence with all derivatives on compact sets and is induced by the complete metric $$d(f, g) := \sum_{\ell = 1}^\infty 2^{-\ell} \frac{\|f-g\|_{\mathcal C^\ell(K_\ell)}}{1+\|f-g\|_{\mathcal C^\ell(K_\ell)}}. $$Here $K_\ell\subseteq \Omega$ is an exhausting sequence of compact sets.
- If $\Omega \subseteq \mathbb{C}$ is an open region, the space $\mathcal{H}(\Omega)$ of holomorphic functions and the space $\mathcal C(\Omega, E)$ of continuous functions from $\Omega$ to a normed vector space $E$, equipped with the compact-open topology uses the exact same diagonal metric structure:$$d(f, g) = \sum_{\ell=1}^\infty 2^{-\ell} \frac{\Vert{}f - g\Vert{}_{L^\infty(K_\ell)}}{1 + \Vert{}f - g\Vert{}_{L^\infty(K_\ell)}}$$and $$d(f, g) = \sum_{\ell= 1}^\infty 2^{-\ell} \dfrac{\sup_{z\in K_\ell}d_M(f(z), g(z))}{1+\sup_{z\in K_\ell}d_M(f(z), g(z))},$$respectively. Unlike $\mathcal{C}^\infty(\Omega)$, no higher derivative norms $\Vert{}\cdot\Vert{}_{\mathcal{C}^\ell}$ are needed in the metric for $\mathcal{H}(\Omega)$. By Cauchy's Integral Formula, uniform convergence on compact sets automatically implies uniform convergence of all derivatives on compact sets. We can see more about this in [[Normal Families of Functions in C]] and [[Space of Continuous Functions From a Region in C]]. 
- Let $X$ be a real vector space. Then we can choose the indiscrete topology for $X$ and make $X$ a topological vector space.
- Let $(X, {\mathscr A}, \mu)$ be a measure space that $\mu(X) <\infty$, denote by $\mathcal L^0(X, {\mathscr A}, \mu)$ the vector space of all real valued measurable functions on $X$, and define $$L ^0(X, {\mathscr A}, \mu) := \mathcal L^0(X, {\mathscr A}, \mu)/\sim $$where the equivalence relation is given by the equality almost everywhere. We define a metric on $L^0(X, {\mathscr A}, \mu)$ by $$d(f, g) := \int \frac{|f-g|}{1+|f-g|}\, d\mu \qquad \text{for }f, g\in \mathcal L^0(X, {\mathscr A}, \mu). $$Then $L^0(X, {\mathscr A}, \mu)$ is a topological vector space with the topology induced by $d$. We see that $L^0(X, {\mathscr A}, \mu)$ is not locally convex in general. 

**Th:** Let $X$ be a real vector space, let $\mathcal F$ be a set of real valued linear functionals on $X$, let $\tau$ be the weak topology induced by $\mathcal F$, meaning the weakest topology such that all elements of $\mathcal F$ are continuous. Then the following statements hold.
- $(X, \tau)$ is a locally convex topological vector space.
- A sequence $x_n\in X$ converges to an element $x\in X$ with respect to the topology $\tau$ iff $f(x) = \lim_{n\to\infty} f(x_n)$ for all $f\in \cal F$.
- The topological space $(X, \tau)$ is Hausdorff iff $\cal F$ *separates points*, i.e. for every nonzero vector $x\in X$ there exists a linear functional $f\in \cal F$ such that $f(x)\ne 0$. 
In this case, we have a special notation for the topology $\tau$, we use $\sigma(X, \mathcal F)$ or $\langle X, \mathcal F\rangle$ to denote it. 

**Example:** Let $I$ be any set and consider the space $X:= \Bbb R^I$ of all functions $x: I \to\Bbb R$. This is a real vector space. For $i\in I$ denote the evaluation map at $i$ by $\pi_i: \Bbb R^I \to\Bbb R$, i.e. $\pi_i(x) := x(i)$ for $x\in \Bbb R^I$. Then $\pi_i: X \to\Bbb R$ is a linear map for every $i\in I$. Let $$\pi:= \{\pi_i\mid i\in I\} $$be the collection of all these evaluations. Let us note that the product topology is the topology on $\Bbb R^I$ is the weak topology induced by $\pi$, thus $\Bbb R^I$ is a locally convex Hausdorff topological vector space with the product topology. 

**Lemma:** Let $X$ be a vector space and let $n\in\Bbb N^+$. Then the following hold for every $n$-tuple $\Lambda_1,\dots, \Lambda_n: X\to\Bbb F$ of linear independent linear functionals on $X$.
- There exist vectors $x_1,\dots, x_n\in X$ such that  $$\Lambda_i(x_j) = \delta_{ij}. $$
- If $\Lambda:X\to\Bbb F$ is a linear functional such that $\bigcap_{i = 1}^n \ker(\Lambda_i) \subseteq\ker(\Lambda)$, then $\Lambda\in\text{span}\set{\Lambda_1,\dots, \Lambda_n}$.

**Lemma:** Let $X$ be a vector space and let $\Lambda_1,\dots, \Lambda_n: X\to\Bbb R$ and $\Lambda: X\to\Bbb R$ be a linear functionals. Then the following are equivalent.
- $\bigcap_{i = 1}^n \ker(\Lambda_i) \subseteq\ker(\Lambda)$.
- $\Lambda\in\text{span}\set{\Lambda_1,\dots, \Lambda_n}$
- There exists a constant $c\ge 0$ such that $$|\Lambda(x)| \le c \max_{1\le i \le n} |\Lambda_i(x)| \qquad \text{for all }x\in X. $$
**Th (The topology $\sigma(X, \mathcal F)$:** Let $X$ be a vector space and let $\mathcal F\subseteq \mathcal L(X, \Bbb F)$ be a linear subspace of all linear functionals on $X$. This topology has the following properties.
- A linear functional $\Lambda:X \to\Bbb F$ is continuous iff it has a closed kernel iff $\Lambda\in\cal F$.
- The closure of a linear subspace $E\subseteq X$ is $\overline E \subseteq \bigcap\{\ker(\Lambda) \mid \Lambda\in \mathcal F, E\subseteq \ker(\Lambda)\}$.
- A linear subspace $E\subseteq X$ is closed iff, for all $x\in X$, $$x\in E \quad \iff \quad   \Lambda(x) = 0 \text{ for all }\Lambda\in \mathcal F \text{ such that }E\subseteq \ker (\Lambda). $$
- A linear subspace $E\subseteq X$ is dense iff, for all $\Lambda\in \cal F$, $$E\subseteq \ker(\Lambda) \implies \Lambda = 0. $$
