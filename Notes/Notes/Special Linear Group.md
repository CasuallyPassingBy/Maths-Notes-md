---
tags:
  - GroupTheory
  - DifferentialGeometry
---
Subjects: [[Group Theory]], [[Differential Geometry]]
Links: [[General Linear Group]], [[Lie Groups]], [[Rings and Fields]], [[Normal Subgroups and Quotient Groups]], [[Lie Subgroups]], [[Unitary Group]], [[Matrix Groups]]

**Def:** We call the special linear group $\text{SL}(n, R)$ of degree $n$ over the commutative ring $R$ is the set of $n\times n$ matrices with determinant $1$, with the group operations of ordinary matrix multiplication and matrix inversion. This is the normal subgroup of the [[General Linear Group]] given by the kernel of the determinant. 

**Prop:** If $K$ is a field, then we see that $\text{det}: \text{GL}(n, K) \to K^\times$ is a group homomorphism, $\text{SL}(n, K) = \ker(\text{det})$, and $$\text{GL}(n, K)/\text{SL}(n, K) \cong K^\times. $$
**Def:** We say that a matrix $A$ is a scalar $n\times n$ matrix if $A = \lambda I_n$, where $I_n$ is the identity matrix, and $\lambda\in F^\times$. The set of scalar matrices is denoted by $\text Z(n, F)$. We also consider the set $\text{SZ}(n, K) = \text{SL}(n , F) \cap \text Z(n, F)$. Note that $\lambda I_n\in \text{SZ}(n, F)$ iff $\lambda^n = 1$.

**Th:** $Z(\text{SL}(n, F)) = \text{SZ}(n, F)$.

**Cor:** $\text{SZ}(n, F) \trianglelefteq \text{SL}(n, F)$. 

The group when we consider $\text{SL}(n, F)/\text{SZ}(n, F)$ is called the [[projective special linear group]].


# Special Linear Group over $\Bbb F_p$

**Prop:** We see that $$|\text{SL}(n, \Bbb F_p)| = \frac 1{p-1}\prod_{k <n} (p^n -p^k). $$
# Special Linear Group over $\Bbb R$

**Prop:** $\text{SL}(n, \Bbb R)$ is an embedded Lie subgroup of $\text{GL}(n, \Bbb R)$ of dimension $n^2-1$.

**Prop:** $Z(\text{SL}(2n, \Bbb R)) = \{\pm I\}$ and $Z(\text{SL}(2n+1, \Bbb R)) = \{I\}$. 

**Prop:** $\text{SL}(n, \Bbb C)$ is an embedded $(2n^2-2)$-dimensional Lie subgroup of $\text{GL}(n, \Bbb C)$. 

We can calculate the Lie algebra of $\text{SL}(n,\Bbb R)$ and it is $$\mathfrak {sl}(n, \Bbb R) = \{A \in {\frak gl}(n,\Bbb R) \mid \text{tr}(A) = 0\}. $$
**Prop:** We can get $\text{SL}(n, \Bbb R)$ is diffeomorphic to $\text{SO}(n) \times \Bbb R^{(n(n+1)/2)-1}$. 

**Prop:** Suppose $A\in \text{SL}(n, \Bbb R)$ is of the form $e^B$ for some $\mathfrak{sl}(n, \Bbb R)$. Then $A$ has a square root in $\text{SL}(n ,\Bbb R)$, meaning there is a matrix $C\in \text{SL}(n, \Bbb R)$ such that $C^2 =A$. 

**Obs:** We know that the map $\exp: \mathfrak{sl}(2, \Bbb R) \to \text{SL}(2, \Bbb R)$ is not surjective.

**Prop:** $\text{SL}(n, \Bbb R)$ is diffeomorphic to $\text{SO}(n) \times \Bbb R^{n(n+1)/2 -1 }$. We see that $\text{SL}(n ,\Bbb R)$ is connected.

**Prop:** Let $G$ be the fundamental covering group of $\text{SL}(2, \Bbb R)$. Then $G$ does not admit a faithful representation.

# Special Linear Group over $\Bbb C$

**Prop:** The complex special linear group $\text{SL}(n,\Bbb C)$ is an embedded $(2n^2-2)$-dimensional Lie subgroup of $\text{GL}(n, \Bbb C)$. 

**Prop:** $\text{SL}(n, \Bbb C)$ is diffeomorphic to $\text{SU}(n) \times \Bbb R^{n^2 -1 }$. We see that $\text{SL}(n ,\Bbb C)$ is connected, and $\text{SL}(2, \Bbb C)$ is simply connected.