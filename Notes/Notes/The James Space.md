---
tags:
  - FunctionalAnalysis
---
Subjects: [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Reflexive Banach Spaces]], [[Topological Dual Vector Space]], [[The Principle of Uniform Boundedness and Banach-Steinhaus]], [[Schauder Basis]]

**Def:** Let $\mathcal P = [\omega]^{<\omega}$, and write the elements of $\cal P$ of the form $\mathbf p = (p_1,\dots, p_k)$ with $1\le p_1<p_2<\dots <p_k$. For each $\mathbf p = (p_1,\dots, p_k)\in \cal P$ and each sequence $x = (x_i)_{i<\omega}$ of real numbers define the number $\|x\|_\mathbf p\in [0,\infty)$ by $\|x\|_\mathbf p = 0$ when $k = 1$ and by $$\| x\|_\mathbf p := \sqrt{\frac12 \left(\sum_{j= 1}^{k-1} |x_{p_j} - x_{p_{j+1}}|^2+ |x_{p_k} - x_{p_1}|^2\right)} $$when $k\ge 2$. The *James space* is the normed vector space defined by $$J := \left\{x\in c_0 \; \left\rvert\; \sup_{\mathbf p\in \mathcal P} \|x\|_p <\infty\right.\right\} $$and $$\|x\|_J := \sup_{\mathbf p\in \cal P} \|x\|_\bf p$$for $x\in J$. 

**Lemma:** The set $J$ is a linear subspace of $c_0$ and $\|\cdot\|_J$ is a norm on $J$, With this norm $J$ is a Banach space. Moreover,  $$\|x\|_\infty \le \|x\|_J \le \sqrt 2\|x\|_2 $$for all $x\in c_0$, and thus $\ell^2\subseteq J \subseteq c_0$.

We now must introduce an equivalent norm to $\|\cdot\|_J$. For every sequence $x$ of real numbers and every $\mathbf p = (p_1,\dots, p_k)\in \cal P$ define $\||x|\|_\mathbf p= |x_{p_1}|$  in the case of $k = 1$ and $$\|| x|\|_\mathbf p := \sqrt{\frac12 \left(|x_{p_1}|^2+\sum_{j= 1}^{k-1} |x_{p_j} - x_{p_{j+1}}|^2+ |x_{p_k}|^2\right)} $$in the case $k \ge 2$. Denote the supremum of these numbers over $\mathbf p\in \cal P$ by $$\||x|\|_J := \sup_{\mathbf p\in\cal P} \||x|\|_\mathbf p. $$
**Lemma:** Every $x\in c_0$ satisfies the inequalities$$\frac1{\sqrt2}\|x\|_J \le \||x|\|_J \le \|x\|_J. $$Moreover, the function $J \mapsto [0,\infty): x \mapsto \||x|\|_J$ is a norm.

**Lemma:** The subspace $\ell^2$ is dense in $J$. 

We remember that the standard basis vectors $e_i := (\delta_{ij})_{j<\omega}$. 

**Lemma:** For each $n\in\Bbb N ^+$ define the projection $\Pi_n: J \to J$ by $$\Pi_n(x) := \sum_{i < n} x_i e_i \qquad \text{for  } x= (x_i)_{i<\omega} \in J.$$Then $$\|\Pi_n(x)\|_J \le \|x\|_J, \qquad \|x-\Pi_n(x) \|_J \le \|x\|_J $$for all $n\in\Bbb N^+$ and all $x\in J$, and $$\lim_{n \to \infty}\|x-\Pi_n(x)\|_J = 0 $$for all $x\in J$. 

We are interested in the dual space of the James space $J$. If we fix a bounded linear functional $\Lambda: J \to\Bbb R$. We see that $\ell^2\hookrightarrow J$ is bounded linear operator and, it has a dense image. Thus the composition of $\Lambda$ with the inclusion is just $\Lambda|_{\ell^2}: \ell^2\to\Bbb R$. By the [[Hilbert Spaces#^5caf0d|Riesz representation theorem]] there exists a unique element $y\in \ell^2$ such that$$\Lambda(x) =\langle x , y\rangle  $$for all $x\in \ell^2\subseteq J$, and conversely, $\Lambda$ is uniquely determined by the sequence $y\in\ell^2$. Thys the dual space of $J$ can be identified with the space of all $y\in \ell^2$ such that $$\|y\|_{J^*} := \sup_{0\ne x\in \ell^2} \frac{|\langle x, y\rangle|}{\|x\|_J }<\infty. $$
We see that for every $y\in J^*$ satisfies the inqualities $$\frac1{\sqrt 2} \|y\|_2 \le \|y\|_{J^*} \le \|y\|_ 1.$$Thus there are canonical inclusions  $$\ell^1 \subseteq J^* \subseteq \ell^2 \subseteq J \subseteq c_0.$$
Under our identification of $J^*$ with a subspace of $\ell^2$, the dual operator of the projection $\Pi_n: J\to J$ is the operator $$\Pi_n: J^* \to J^*, \qquad \Pi_n(y) := \sum_{i <n } y_i e_i \quad \text{for }y = (y_i)_{i<\omega}\in J^*.$$Thus it follows from that $$\|\Pi_n(y) \|_{J^*} \le \|y\|_{J^*}, \qquad \|y-\Pi_n(y)\|_{J^*} \le \|y\|_{J^*} $$for all $y\in J^*$ and all $n\in\Bbb N^+$. Moreover, the dual space of $c_0$ can be identified with $\ell^1$ and the dual operator of the inclusion $J \hookrightarrow c_0$ is then the inclusion $\ell^1\hookrightarrow J^*$. 

**Lemma:** Every $y\in J^*$ satisfies $$\lim_{n \to\infty} \|y-\Pi_n(y) \|_{J^*} = 0. $$

**Lemma:** Let $z = (z_j)_{j<\omega} \in \ell^\infty$ be a sequence that such that $$\sup_{\mathbf p\in \cal P} \max\{\|z\|_\mathbf p, \||z|\|_\mathbf p\}<\infty $$and let $\Lambda: J^* \to\Bbb R$ be a linear map defined by $$\Lambda(y) := \lim_{n \to\infty}\langle y, \Pi_n(z)\rangle.$$Then $z$ is a Cauchy sequence and the sequence $x := (x_i)_{i<\omega}$, defined by $$\lambda:= \lim_{n\to\infty} z_j, \qquad x_i := z_i -\lambda \quad \text{for }i<\omega, $$is an element of $J$. Also, $$\Lambda(y) = \lim_{n\to\infty} \langle y,\Pi_n(x)\rangle + \lambda \lim_{n\to\infty}\sum_{i = 0}^n y_i $$exists for every $y\in J^*$. Additionally, $$\|\Lambda \| = \sup_{\mathbf p\in \cal P}\max\{\|z\|_\mathbf p, \||z|\|_\mathbf p\}. $$

**Th (James):** The James space $J$ is isometrically isomorphic to its bidual space $J^{**}$ and the image of the canonical inclusion $\iota:J\to J^{**}$ has codimension one in $J^{**}$. 

The standard basis $(e_n)_{n<\omega}$ of the James space $J$ is a normalized monotone Schauder basis and, it is shrinking. It is not boundedly complete, because the constant sequence $x_i= 1$ satisfies $\|\sum_{k = 0}^n e_k\|_J = 1$, however the sequence $\sum_{k = 0}^n e_k$ does not converge in $J$.

The standard basis $(e_n)_{n<\omega}$ of the dual space $J^*$ is again normalized and monotone. We see that this basis is boundedly complete. However, it is not shrinking, because the closure of the span of the dual space on $J^{**}$ is the proper subspace $J\subseteq J^{**}$. 

Let us note that the James space $J$ does not admit an unconditional Schauder basis.

We also know that the James space cannot have a complex structure. If $J$ admitted a complex structure, then we could induce a complex structure on $J^{**}/\iota[J]$ which is one dimensional and hence a contradiction. 

if we consider the product $$X:= J\times J^*$$of the James space $J$ with its dual, equipped with the norm$$\|(x,y)\|_X  := \sqrt{\|x\|^2_J + \|y\|^2_{J^*}}\quad \text{for }(x,y)\in J\times J^*. $$Then $X$ is isometrically isomorphic to its dual space. However, it is not reflexive. 

The James space  $J$ is an example of a nonreflexive Banach space whose bidual space is separable. 

The James space $J$ is an example of an infinite-dimensional Banach space that it is not isomorphic to the product $$X := J \times J.$$This is because the canonical inclusion $\iota:X \to X^{**}$ has codimension $2$. Moreover, $X$ admits a complex structure and $J$ does not. 