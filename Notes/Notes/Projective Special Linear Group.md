---
tags:
  - GroupTheory
---
Subjects: [[Group Theory]]
Links: [[Projective Linear Group]], [[Special Linear Group]]

**Def:** Let $V$ be a finite dimensional vector space over $K$. We say that a linear transformation $T$ is a *scalar transformtion* if $T = \lambda I$, where $I$ is the identity fucntion, and $\lambda\in K^\times$. The set of scalar transformations on $V$ is denoted by $\text Z(V)$. We also consider the set ${\text{SZ}(V) = \text{SL}(V) \cap \text Z(V)}$. Note that $\lambda I\in \text{SZ}(V)$ iff $\lambda^n = 1$.

**Def:** We say that a matrix $A$ is a scalar $n\times n$ matrix if $A = \lambda I_n$, where $I_n$ is the identity matrix, and $\lambda\in F^\times$. The set of scalar matrices is denoted by $\text Z(n, F)$. We also consider the set $\text{SZ}(n, K) = \text{SL}(n , F) \cap \text Z(n, F)$. Note that $\lambda I_n\in \text{SZ}(n, F)$ iff $\lambda^n = 1$.

**Th:** $Z(\text{SL}(n, F)) = \text{SZ}(n, F)$.

**Cor:** $\text{SZ}(n, F) \trianglelefteq \text{SL}(n, F)$. 

**Def:** Let $V$ be a finite dimensional vector space over $K$. We define the *projective special linear group* by $$\text{PSL}(V) := \text{SL}(V)/\text{SZ}(V). $$It is analogous, when we are considering $n\times n$ matrices, $$\text{PSL}(n, K) := \text{SL}(n, K)/\text{SZ}(n, K). $$
# Projective Special Linear Group over $\Bbb F_p$

**Prop:** If $d = \gcd(n, p-1)$, then $d = |\text{SZ}(n, \Bbb F_p)|$.

**Cor:** If $d = \gcd(n, p-1)$, then $$|\text{PSL}(n, \Bbb F_p)| =  \frac{1}{d(p-1)} \prod_{k <n } (p^n -p^k). $$
**Def:** If $\lambda \in K\setminus \{0\}$ and if $i \ne j$, then we denote $E_{ij} (\lambda)$ to be the $n\times n$ matrix that is equal ti $I_n$ except that in the entry $(i, j)$ it is equal to $\lambda$. We say that $E_{ij}(\lambda)$ is a *transvección*. In the language of [[Elementary Matrix Operations and Elementary Matrices|elementary matrices]] we see that it is a combination of type $2$ and $3$.

**Prop:** Every matrix $A\in \text{GL}(2, \Bbb F_p)$ can be written of the form $TD$ where $T$ is a product of transvections, and $D$ is the diagonal matrix $\text{diag}(1, \det A)$. In particular, every matrix in $\text{SL}(2, \Bbb F_p)$ is a product of transvections.

**Lemma:** If $H$ is a normal subgroup of $\text{SL}(2, \Bbb F_p)$ and $H$ has a transvection $E_{ij}(\lambda)$, then ${H = \text{SL}(2, \Bbb F_p)}$. 

**Th:** If $p> 3$, then $\text{PSL}(2, \Bbb F_p)$ is [[Simple Groups|simple]].

**Prop:** $\text{PSL}(2, \Bbb F_5) \cong A_5$. 

**Prop:** $\text{PSL}(2, \Bbb F_2) \cong S_3$. We see that if ${P := \left\{\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}, \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}\right\}}$ is a normal Sylow $3$-subgruop of $\text{PSL}(2, \Bbb F_2)$, $P = [\text{PSL}(2, \Bbb F_2), \text{PSL}(2, \Bbb F_2)]$, and $P$ is isomorphic a cyclic group of order $3$. 

**Prop:** $\text{PSL}(2, \Bbb F_3) \cong A_4$. We see that the subgroup ${P := \left\{\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}, \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \begin{pmatrix} 0 & 2 \\ 1 & 0 \end{pmatrix}\right\}}$ is a normal Sylow $2$-subgroup of $\text{PSL}(2, \Bbb F_3)$,  $P = [\text{PSL}(2, \Bbb F_3), \text{PSL}(2, \Bbb F_3)]$, and $P$ is isomorphic to the Klein $4$-group.