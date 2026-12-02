---
tags:
  - Analysis
  - FunctionalAnalysis
---
Subjects: [[Metric and Normed Spaces]], [[Functional Analysis]]
Links: [[Normed Vector Spaces]], [[Complete Metric Spaces]], [[Continuity on Metric Spaces]], [[Norm of Linear Operators for finite dimensions]], [[Space of Linear Transformations]], [[Compactness in Metric Spaces]], [[Dual Vector Spaces]], [[Hilbert Spaces]], [[Series In Banach Spaces]]

If $V=(V, \|\cdot\|_V)$ and $W= (W, \|\cdot\|_W)$ be normed spaces and $T:V\to W$a linear transformation. Then all the following are equivalents:
- $T$ is continuous
- $T$ is continuous at $0$
- There’s a $c >0$ such that $\|Tv\|_W \le c\|v\|_V$ for all $v \in V$, this is called a *bounded transformation*
- $T$ is Lipschitz continuous.
- If $A \subseteq V$ is bounded, then $T[A]$ is bounded.
- there's an $r>0$ such that $T[B(0, r)]$ is bounded.
- Exists $\sup\{\|T(v)\|_W \mid x \in \overline B(0,1) \}$ and it is finite.

We will denote ${\cal B}(V, W)$ to be
$$
	{\cal B}(V, W) :=\{T: V \to W\mid T \text{ is linear and bounded}\}
$$
and we define 
$$
\|T\|_{{\cal B}(V, W)} := \sup_{\substack{v \in V \\ v \ne 0}} \frac{\|Tw\|_W}{\|v\|_V}
$$
We can see that ${\cal B}(V, W)$ is a vector space, and $\| \cdot \|_{{\cal B}(V, W)}$ is a norm, thus, $({\cal B}(V, W), \|\cdot \|_{{\cal B}(V, W)})$ is a normed space. In the case where $W = V$, then it is denoted as $\mathcal B(V)$. If $W$ is the field, then it is denoted as $V^*$ and it is called the *dual space of $V$* or *topological dual of $V$,* and we call the elements of $V^*$ continuous linear functionals. 

We can see that, that since every $T$ is linear then we can divide by the norm of the vector and we get that $v/\|v\|_V \in S_V$
$$
\|T\|_{{\cal B}(V, W)} = \sup_{v\in S_V} \|Tv\|_W
$$
Similarly we get the, that for any $v \in V$, we get that 
$$
	\|Tv\|_W \le \|T\|_{{\cal B}(V, W)}\|v\|_V
$$
We get the following equivalence, for the norm. Let $V, W$ normed spaces and $T\in \mathcal B(V, W)$:
- $\|T \| =  \sup_{v\in S_V} \|Tv\|_W$ 
- $\|T \| =  \sup_{v\in B(0, 1)} \|Tv\|_W$ 
- $\|T \| =  \min\{ k \ge  0\mid k \text{ is a Lipschitz constant for } T\}$ 

If $W$ is a Banach space, then ${\cal B}(V, W)$ is a Banach space with the metric described above.

We get that no matter $V$, then $V^*$ is complete. 

**Prop:** Let $X$ and $Y$ be normed spaces. If $T\in \mathcal B(X, Y)$ and $(T_n)_{n <\omega}$ is a sequence in $\mathcal B(X, Y)$ such that $T_n \to T$, then $T_n x \to Tx$ for each $x\in X$. 

**Prop:** Let $X$, $Y$ and $Z$ be normed spaces. if $S \in \mathcal B(X, Y)$ and $T\in \mathcal B(Y, Z)$, then $TS \in \mathcal B(X, Z),$ and $\|TS \| \le \|T\| \|S\|$. 

**Cor**: Let $S_k \to S$ in $\mathcal B(V, W)$ and $T_k \to T$ on $\mathcal B(W, Z)$, then $T_k \circ S_k \to T\circ S$. 

**Th:** Let $X$ and $Y$ be normed spaces such that $X$ is infinite dimensional and $Y\neq \{0\}$. Then some linear operator from $X$ into $Y$ is unbounded. In particular, every infinite-dimensional normed space has a linear functional on it that's unbounded.

**Th:** Let $X$ and $Y$ be normed spaces such that $X$ is finite dimensional. Then every linear operator from $X$ into $Y$ is bounded, i.e., $\mathcal L(X, Y) = \mathcal B(X, Y)$.

**Def:** Suppose that $Y$ is a linear operator from a normed space into a normed space $Y$. Then $Y$ is an *isomorphism* or a *normed space isomorphism* into $Y$ if it is a homeomorphism. The operator $Y$ is an *isometric isomorphism* of *linear isometry* if $\|Tx \| = \|x\|$ whenever $x\in X$. The space $X$ is *embedded in $Y$* if there is an isometric isomorphism from $X$ into $Y$. The spaces  $X$ and $Y$ are *isomorphic* if there is an isomorphism from $X$ into $Y$, and are *isometrically isomorphic* if there is an isometric isomorphism from $X$ into $Y$. If $X$ and $Y$ are isomorphic, then it is denoted by writing $X \cong Y$.

**Prop:** Let $T$ be a linear operator from a normed space $X$ into a normed space $Y$.
- The operator $T$ is an isomorphism iff there are $s, t >0$ such that $s\|x\| \le \|Tx\| \le t\|x\|$ whenever $x\in X$. 
- If $T$ is an isometric isomorphism, then $T$ is an isomorphism.
- If $X$ is a Banach space and $T$ is an isomorphism, then $T[X]$ is a Banach space.

**Th:** Let $n \in \Bbb N^+$ be a nonnegative integer and let $X$ and $Y$ be $n$-dimensional normed spaces over $\Bbb F$. Then every surjective linear operator from $X$ into $Y$ is an isomorphism.

**Cor:** Let $n \in \Bbb N^+$. Then all $n$-dimensional normed spaces over $\Bbb F$ are isomorphic to each other.

**Cor:** Every finite-dimensional vector space has exactly one norm topology.

**Cor:** For every $n\in \Bbb N^+$, the only norm topology that $\Bbb F^n$ can have is its Euclidean topology.

**Cor:** Every finite-dimensional normed space is a Banach space.

**Cor:** Every finite-dimensional subspace of a normed space is a closed subspace of the space. 

**Cor:** Every finite-dimensional normed space has the Heine-Borel property, that is, the property that all closed and bounded subsets of the space are compact

**Def:** Let $X$ and $Y$ be Banach spaces. A bounded linear operator $A: X\to Y$ is called *invertible* if there exists a bounded linear operator $B:Y \to X$ such that $AB = \text{id}_Y$ and $BA = \text{id}_X$. The operator $B$ is uniquely determined by $A$ and is denoted by $A^{-1}:= B$. It is called the *inverse of $A$*. 

Let us note that if $X$ is a Banach space, then $\mathcal B(X)$ is a Banach algebra. 

**Def:** Let $X$ be a Banach space. The space of invertible linear operators in ${\cal B}(X)$ is denoted by$$\text{Aut}(X) := \{A\in \mathcal B(X) \mid \exists B\in \mathcal B(X) [AB= BA = \text{id}_X]\}.$$The *spectral radius* of a bounded linear operator $A\in \mathcal B(X)$ is the real number $r_A\ge 0$ defined by $$r_A := \lim_{n \to \infty}\|A^n\|^{1/n} = \inf_{n \in \Bbb N^+} \|A^n \|^{1/n} \le \|A\|  $$
**Th:** Let $X$ and $Y$ be Banach spaces. The the following hold.
- If $A\in \mathcal B(X)$ has spectral radius $r_A< 1$, then  $$\text{id}_X -A \in \text{Aut}(X), \quad (\text{id}_X-A)^{-1} = \sum_{n = 0}^\infty A^n.$$
- $\text{Aut}(X)$ is an open subset of $\mathcal B(X)$ with respect to the norm topology and the map $\text{Aut}(X) \to \text{Aut}(X): A \mapsto A^{-1}$ is continuous.
- Let $A, P \in \mathcal B(X)$ be bounded operators. Assume $A$ is invertible and $\|P\| \|A^{-1}\|< 1$. Then $A-P$ is invertible,  $$(A-P)^{-1} = \sum_{n = 0}^\infty (A^{-1}P)^n A^{-1}, \qquad \|(A-P)^{-1} - A^{-1}\| \le \frac{\|P\| \|A^{-1}\|^2}{1-\|P\| \|A^{-1}\|}.$$

**Lemma:** Let $X$ be a complete metric space, let $I$ be any set, and, for each $i\in I$, let $f_i:X\to\Bbb R$ be continuous function. Assume that the family $\{f_i:X\to \Bbb R\mid i \in I\}$ is pointwise bounded. Then there exists a point $x_0\in X$ and $\varepsilon>0$ such that $$\sup_{i \in I}\left(\sup_{x\in B(x_0, \varepsilon)} |f(x_i)|\right)<\infty.  $$
**Uniform BoundednessTheorem:** Let $X$ be a Banach space let $I$ be any set, and, for each $i\in I$, let $Y_i$ be a normed space and let $A_i:X \to Y_i$ be a bounded operator. Assume that the operator family $\{A_i\}_{i\in I}$ is pointwise bounded. Then $$\sup_{i \in I}\|A_i\|<\infty.$$
**Def:** Let $X$ and $Y$ be normed vector spaces. A sequence of bounded linear operators $A_i:X \to Y$, $i<\omega$, is said to *converge strongly* to a bounded linear operator $A:X\to Y$ is $Ax = \lim_{i \to\infty} A_ix$ for all $x\in X$.

**Banach-Steinhaus Theorem:** Let $X$ and $Y$ be Banach spaces and let $A_i: X \to Y$, $i<\omega$, be a sequence of bounded linear operators. Then the following are equivalent.
1. The sequence $(A_ix)_{i<\omega}$ converges in $Y$ for every $x\in X$.
2. $\sup_{i<\omega}\|A_i\|<\infty$ and there is a dense subsets $D\subseteq x$ such that $(A_ix )_{i<\omega}$ is a Cauchy sequence in $Y$ for every $x\in D$.
3. $\sup_{i<\omega} \|A_i\|<\infty$ and there is a bounded linear operator $A:X \to Y$ such that $A_i$ converges strongly to $A$ and $\|A \| \le \liminf_{n\to\infty}\|A_i\|$. 
The equivalence of $1.$ and $3.$ continues to hold when $Y$ is not complete.
The equivalence of $1.$ and $2.$ continues to hold when $X$ is not complete.

**Bilinear Map Corollary:** Let $X$ be a Banach space and let $Y$ and $Z$ be normed spaces. Let $B: X\times Y \to Z$ be a bilinear map. Then the following are equivalent.
- $B$ is bounded. i.e., there is a constant $c\ge 0$ such that  $$\|B(x, y)\|_Z \le c\|x\|_X \|y\|_Y$$for all $x\in X$ and $y\in  Y$.
- $B$ is continuous.
- For every $x\in X$ the linear map $Y\to Z: y \mapsto B(x, y)$ is continuous and, for every $y\in Y$, the linear map $X\to Z: x\mapsto B(x, y)$ is continuous. 