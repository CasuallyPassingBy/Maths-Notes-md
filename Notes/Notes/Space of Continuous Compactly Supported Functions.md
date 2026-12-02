---
tags:
  - MeasureTheory
  - FunctionalAnalysis
---
Subjects: [[Measure Theory]], [[Functional Analysis]]
Links: [[Compactness]], [[Continuous Functions and Homeomorphims]], [[Local Compactness]], [[Hausdorff Spaces]], [[Space of Continuous Functions]], [[Measures on Hausdorff Spaces]]

**Def:** Let $f$ be a continuous real or complex valued function on a topological space $X$. The *support* of $f$, written $$\text{supp}(f) := \text{cl}_X(\{x\in X\mid f(x) \ne 0\}).$$In the case $X$ is a locally compact Hausdorff space, we will denote by $\mathcal C_c(X)$ or ${\mathscr K}(X)$ the set of those continuous function $f:X \to \Bbb R$ for which $\text{supp}(f)$ is compact. Likewise, we will denote $\mathcal C_c(X, \Bbb C)$ or ${\mathscr K}^\Bbb C(X)$ the set of those continuous functions $f:X \to \Bbb C$ for which $\text{supp}(f)$ is compact.

It is clear that $\mathcal C_c(X)$ and $\mathcal C_c(X, \Bbb C)$ are vector spaces over $\Bbb R$ and $\Bbb C$, respectively, and that each function in $\mathcal C_c(X)$ or in $\mathcal C_c(X, \Bbb C)$ is bounded. We see that $\mathcal C_c(X)$ and $\mathcal C_c(X, \Bbb C)$ are subspaces of $C_b(X)$ and $C_b(X, \Bbb C)$, respectively. 

**Prop:** Let $X$ be a locally compact Hausdorff space, let $K$ be a compact subset of $X$, and let $U$ be an open subset of $X$ such that $K \subseteq U$. Then there is a function $f$ that belongs to $\mathcal C_c(X)$, satisfies $\chi_K \le f\le \chi_U$, and is such that $\text{supp}(f)\subseteq U$. 

**Lemma:** Let $X$ be a locally compact Hausdorff space, let $K$ be a compact subset of $X$, and let $U_1$ and $U_2$ be open subsets of $X$ such that $K\subseteq U_1\cup U_2$. Then there are compact sets $K_1$ and $K_2$ such that $K = K_1 \cup K_2$, $K_1\subseteq U_1$, and $K_2\subseteq K_2$. 

**Prop:** Let $X$ be a locally compact Hausdorff space, let $f\in \mathcal C_c(X)$, and let $U_1, \dots, U_n$ be open subsets of $X$ such that $\text{supp}(f) \subseteq \bigcup_{i = 1}^nU_i$. Then there are functions $f_1,\dots, f_n$ such that $f = f_1+f_2+\dots + f_n$ and such that $\text{supp}(f_i)\subseteq U_i$ for each $1\le i \le n$. Furthermore, if the function $f$ is nonnegative, then the functions $f_1,\dots, f_n$ can be chosen so that all are nonnegative.

**Prop:** Let $X$ be a locally compact Hausdorff space, let $K_1, \dots, K_n$ be disjoint compact subsets of $X$, and let $\alpha_1,\dots, \alpha_n$ be real/complex numbers. Then there is a function $f$ that belongs to $\mathcal C_c(X)$ or $\mathcal C_c(X, \Bbb C)$ and satisfies
- $f(x) = \alpha_i$ if $x\in K_i$ for each $1\le i \le n$, and 
- $\|f\|_\infty = \max\{|a_i|\mid 1\le i \le n\}.$ 

**Prop:** Let $X$ be a locally compact Hausdorff space. Then $\mathcal C_c(X)$ and $\mathcal C_c(X, \Bbb C)$ are dense subspaces of $\mathcal C_0(X)$ and $\mathcal C_0(X, \Bbb C)$. 

**Prop:** Let $X$ be a locally compact Hausdorff space, let $\mathscr A$ be a $\sigma$-algebra on $X$ that includes $\mathcal B(X)$, and let $\mu$ be a regular measure on $(X, {\mathscr A})$. Suppose that $1\le p <\infty$. Then $\mathcal C_c(X)$ is  dense subspace of $\mathscr L^p(X, {\mathscr A}, \mu, \Bbb F)$ and so determines a dense subspace of $L^p(X, {\mathscr A}, \mu, \Bbb F)$. 

**Prop:** Let $X$ be a locally compact Hausdorff space, and let $\mu$ be a regular Borel measure on $X$. A point $x\in X$ belongs to $\text{supp}(\mu)$ iff every nonnegative function $f$ in $\mathcal C_c(X)$ that satisfies $f(x) > 0$ also satisfies $\int f\,d\mu > 0$. 

**Lusin's Theorem:** Let $X$ be a locally compact Hausdorff space, let $\mathscr A$ be a $\sigma$-algebra on $X$ that includes $\mathcal B(X)$, and let $\mu$ be a regular measure on $(X, {\mathscr A})$, and let $f:X \to \Bbb C$ be $\mathscr A$-measurable. If $A\in \mathscr A$ and satisfies $\mu(A) <\infty$ and if $\varepsilon>0$, then there is a compact subset $K$ of $A$ such that $\mu(A\setminus K) <\varepsilon$ and such that the restriction of $f$ to $K$ is continuous. Moreover, there is a function $g\in \mathcal C_c(X, \Bbb F)$ that agrees with $f$ at each point in $K;$ if $A\neq\varnothing$ and $f$ is bounded on $A$, then the function $g$ can be chosen so that $$ \sup\{|g(x)|\mid x\in X\} \le\sup \{|f(x)|\mid x\in A\}.$$

**Def:** Let $X$ be an arbitrary set and that $\mathscr H$ is a family of $\overline{\Bbb R}$-valued functions on $X$. Then $\mathscr H$ is *directed upward* if for each $h_1, h_2$ of functions in $\mathscr H$ there is a function $\mathscr H$ that satisfies $h_1\le h$ and $h_2\le h$. Meaning that $\mathscr H$ is directed upwards if $\mathscr H$ is a [[Directed Sets|directed set]].

**Prop:** Let $X$ be a locally compact Hausdorff space, let $\mathscr A$ be a $\sigma$-algebra on $X$ that includes $\mathcal B(X)$, and let $\mu$ be a regular measure on $(X, {\mathscr A})$. Suppose that $f: X \to [0,\infty]$ is lower [[Semicontinuity|semicontinuous]] and that $\mathscr H$ is a family of nonnegative lower semicontinuous functions that is directed upward and satisfies $$f(x) = \sup\{h(x) \mid h\in {\mathscr H}\} $$at each $x\in X$. Then  $$\int f\, d\mu = \sup \left\{\left. \int h\, d\mu \;\right\rvert\; h\in {\mathscr H}\right\}. $$
**Prop:** Let $X$ be a locally compact Hausdorff space, and let $f$ be a nonnegative lower semicontinuous function on $X$. Then  $$f(x) = \sup\{g(x) \mid g\in \mathcal C_c(X) \land 0\le g\le f\} $$ holds at each $x\in X$. 

# Riesz Representation Theorem

**Obs:** Let $X$ be a locally compact Hausdorff space. We want to study the relationship between regular measures on $X$ and linear functionals on $\mathcal C_c(X)$. The first thing to note is that each function in $\mathcal C_c(X)$ is integrable with respect to each measure on $X$. It follows that if $\mu$ is regular Borel measure on $X$, then $f\mapsto \int f\, d\mu$ defines a linear functional on $\mathcal C_c(X)$. 

**Def:** A linear functional $I$ on $\mathcal C_c(X)$ is *positive* if for each nonnegative $f\in\mathcal C_c(X)$ we have that $I(f) \ge 0$. Note that if $\mu$ is a regular Borel measure on $X$, then the functional $f\mapsto\int f\, d\mu$ is positive. We see that a positive linear functional $I$ on $\mathcal C_c(X)$ is order preserving, in the sense that if $f, g\in \mathcal C_c(X)$ and satisfy $I(f) \le I(g)$. 

Let $U$ be an open subset of locally compact Hausdorff space $X$. We will often deal with functions $f$ that belong to $\mathcal C_c(X)$ and satisfy $$0 \le f\le \chi_U.$$Among the functions $f\in \mathcal C_c(X)$ that satisfy $0 \le f\le \chi_U$, those that also satisfy $\text{supp}(f) \subseteq U$ are especially nice to deal with; accordingly we will write $f \prec U$ to indicate that $f$ satisfy both conditions.

**Lemma:** Let $X$ be a locally compact Hausdorff space, and let $\mu$ be a regular Borel measure on $X$. If $U$ is an open subset of $X$, then $$\begin{align*}
\mu(U) &= \sup\left\{ \left. \int f\, d\mu \; \right\vert\; f\in \mathcal C_c(X) \land 0 \le f\le \chi_U\right\} \\
 &= \sup\left\{ \left. \int f\, d\mu \; \right\vert\; f\in \mathcal C_c(X) \land f\prec U\right\}
\end{align*} $$
**Def:** Let $X$ be a locally compact Hausdorff space, and let $I$ be a linear functional on $\mathcal C_c(X).$ We can define $\mu^*$ on the open subsets of $X$ by $$\mu^*(U) := \sup\{I(f) \mid f\in \mathcal C_c(X) \land f \prec U\}, $$and then extend it to all subsets of $X$ by $$\mu^*(A) := \inf\{\mu^*(U) \mid U\in \tau \land A\subseteq U\}.$$
 **Lemma:** Let $X$ be a locally compact Hausdorff space, and let $I$ be a linear functional on $\mathcal C_c(X)$, and let $\mu^*$ be defined just  as above. Then $\mu^*$ is an [[Outer Measures|outer measure]] on $X$, and every Borel subset of $X$ is $\mu^*$-measurable. 

**Lemma:** Let $X$ be a locally compact Hausdorff space, and let $I$ be a linear functional on $\mathcal C_c(X)$, and let $\mu^*$ be defined just  as above. Suppose that $A$ is a subset of $X$ and that $f$ belongs to $\mathcal C_c(X)$. If $\chi_A \le f$, then $\mu^*(A) \le I(f)$, while $0 \le f\le \chi_A$ and if $A$ is compact, then $I(f) \le \mu^*(A)$. 

**Prop:** Let $X$ be a locally compact Hausdorff space, and let $I$ be a linear functional on $\mathcal C_c(X)$, and let $\mu^*$ be defined just  as above, let $\mu$ be the restriction of $\mu^*$ to $\mathcal B(X)$, and let $\mu_1$ be the restriction of $\mu^*$ to the $\sigma$-algebra ${\mathscr M}_{\mu^*}$ of $\mu^*$-measurable sets. Then $\mu$ and $\mu_1$ are regular measures, and $$\int f\, d\mu = \int f\, d\mu_1 = I(f) $$holds for each $f\in \mathcal C_c(X)$.

**Riesz–Markov–Kakutani Representation Theorem:** Let $X$ be a locally compact Hausdorff space, and let $I$ be a linear functional on $\mathcal C_c(X)$. Then there is a unique regular Borel measure such that $$I(f) = \int f\,d\mu $$holds for each $f\in \mathcal C_c(X)$. 

## The $\mu^*$-measurable Sets

For this section, let $X$ be a locally compact Hausdorff space, $I$ be a positive linear functional on $\mathcal C_c(X)$. We defined an outer measure $\mu^*$ by $$\mu^*(U) := \sup\{I(f) \mid f\in \mathcal C_c(X) \land f \prec U\}, $$whenever $U$ is an open subset of $X$ and if $A\subseteq X$ $$\mu^*(A) := \inf\{\mu^*(U) \mid U\in \tau \land A\subseteq U\}.$$Let ${\mathscr M}_{\mu^*}$ be the $\sigma$-algebra of $\mu^*$-measurable sets. We know that $\mathcal B(X) \subseteq {\mathscr M}_{\mu^*}$, and that the restrictions $\mu$ and $\mu_1$ of $\mu^*$ to $\mathcal B(X)$ and to ${\mathscr M}_{\mu^*}$ are regular measures.

**Prop:** Let $X$ be a locally compact Hausdorff space, and let $\mu^*$ and ${\mathscr M}_{\mu^*}$ be as above. If $B\subseteq X$, then the following statements are equivalent.
- $B \in {\mathscr M}_{\mu^*}$.
- If $U$ is an open subset of $X$ and $\mu^*(U)$ is finite, then $B\cap U \in {\mathscr M}_{\mu^*}$.
- If $K$ is a compact subset of $X$, the $B\cap K \in{\mathscr M}_{\mu^*}$.

**Lemma:** Let ${\mathscr A}$ be a $\sigma$-algebra on $X$ that includes $\mathcal B(X)$, and let $\mu$ be a regular measure on $(X, {\mathscr A})$. If $K$ is a compact subset of $X$ such that $\mu(K)>0$, then there is a compact subset $K_0$ of $K$ such that $\mu(K_0) = \mu(K)$ and such that each open subset $U$ of $X$ that meets $K_0$ satisfies $\mu(U\cap K_0) > 0$. 

**Prop:** There is a disjoint of family ${\mathscr C}_0$ of compact subsets of $X$ such that
- if $K\in {\mathscr C}_0$ then $\mu_1(K)>0$,
- if $U$ is an open, if $K \in {\mathscr C}_0$ and if $U\cap K \neq \varnothing$ then $\mu_1(U \cap K) > 0$, 
- if $\mu^*(A)<\infty$, then $A\cap K \neq \varnothing$ for only countably many sets $K$ in ${\mathscr C}_0$, and $$\mu^*(A) = \sum_K \mu^*(A \cap K), $$in addition, if $A\in \mathscr M_{\mu^*}$, then even every $\mu^*$ can be changed with $\mu_1$,
- a subset $A$ of $X$ belongs to ${\mathscr M}_{\mu^*}$ iff for each $K\in {\mathscr C}_0$ the set $A\cap K$ belongs to ${\mathscr M}_{\mu^*}$, and
- a function $f: X\to\Bbb R$ is ${\mathscr M}_{\mu^*}$-measurable iff for each $K\in {\mathscr C}_0$ the function $f\chi_K$ is ${\mathscr M}_{\mu^*}$-measurable. 

**Th:** The map $T$ given by $$T_{\langle g\rangle}(\langle f\rangle) := \int fg\, d\mu$$is an isometric isomorphism of $L^\infty(X, {\mathscr M}_{\mu^*}, \mu_1)$ onto $(L^1(X, {\mathscr M}_{\mu^*}, \mu_1))^*$. 

**Obs:** It is natural to ask whether in the theorem above the measure space $(X, {\mathscr M}_{\mu^*}, \mu_1)$ can be replaced by $(X, \mathcal B(X), \mu)$. This change can be of course made if $\mu_1$ and $\mu$ are $\sigma$-finite and also be made in certain situations; it cannot be made in general.

**Lemma:** Suppose that $1\le p<\infty$. If $f\in \mathscr L^p(X, \mathscr M_{\mu^*}, \mu_1)$, then there is a function that belongs to $\mathscr L^p(X, \mathcal B(X), \mu)$ and agrees with $f$ $\mu$-almost everywhere.

**Th:** $L^p(X, \mathscr M_{\mu^*}, \mu_1)$ and $L^p(X, \mathcal B(X),\mu)$ are isometrically isomorphic to one another. 

**Prop:** Let $f: X \to \Bbb R$. If for each compact subset $K$ of $X$ and each $\varepsilon>0$ there is a compact subset $L$ of $K$ such that
- $\mu_1(K\setminus L) <\varepsilon$, and
- the restriction of $f$ to $L$ is continuous,
then $f$ is $\mathscr M_{\mu^*}$-measurable. 

**Prop:** Let $X$ be a locally compact Hausdorff space, and let $\mathscr A$ be a $\sigma$-algebra on $X$ that includes $\mathcal B(X)$, and let $\nu$ be a regular measure on $(X, {\mathscr A})$. If we define a positive linear functional $I$ on $\mathcal C_c(X)$ by $I(f) := \int f\, d\nu$, then $\mu^*, \mathscr M_{\mu^*}$, and $\mu_1$ are associated to $I$ as in this section, then ${\mathscr A}\subseteq \mathscr M_{\mu^*}$, and $\nu$ is the restriction of $\mu_1$ to $\mathscr A$. 