---
tags:
  - GroupTheory
  - DifferentialGeometry
---
Subjects: [[Group Theory]], [[Differential Geometry]]
Links: [[Lie Groups]], [[Matrix Representation of Linear Transformations]], [[Automorphism Group]], [[Trace of Matrix]], [[Special Linear Group]], [[Topological Connectedness]], [[Matrix Groups]]

If $V$ is a vector space over the field $F$, the general linear group of $V$ is defined as ${\text{GL}(V) := \text{Aut}(V)}$. This related to the [[automorphism group]] in any category

Let $F$ being an field, and $\text{M}(n, F)$ be the set of all $n \times n$ matrices over the field $F$. Then $\text{GL}(n, F) := \{ A \in \text{M}(n , F) \mid \det A \neq 0\}$. 

If $V$ has finite dimension $n$, then $\text{GL}(V)$ and $\text{GL}(n ,F)$ are isomorphic. This is because we have the matrix representation of linear transformations. 

There's a natural action of $\text{GL}(V)$ on $V$. Let $T\in \text{GL}(V)$ and $v\in V$, we define the action via  ${T\cdot v := Tv}$. Additionally, given a finite ordered base $\beta$, we see that $A\cdot v := T_A v$, where ${A\in \text{GL}(n, F)}$, and $T_A$ is the corresponding linear transformation. Furthermore, we see that this action is *compatible* with the structure of $V$. In particular, if $v, w\in V$, $\lambda\in F$, and $A\in \text{GL}(n, F)$:
- $A \cdot (v+w) = A \cdot v + A\cdot w$, and
- $A\cdot (\lambda v) = \lambda A\cdot v$. 

**Lemma:** Let $A$ be a $2\times 2$ matrix over a field $k$. If $A$ is not a scalar multiple of the identity matrix, then $A$ is similar to the matrix $$\begin{pmatrix}0 & -\det(A) \\ 1 & \text{tr}(A)\end{pmatrix} $$
**Cor:** Two non scalar $2\times 2$ matrices over $k$ are similar iff they have the same eigenvalues. 

**Def:** We say that a matrix $A$ is a scalar $n\times n$ matrix if $A = \lambda I_n$, where $I_n$ is the identity matrix, and $\lambda\in F^\times$. The set of scalar matrices is denoted by $\text Z(n, F)$. 

**Th:** $Z(\text{GL}(n, F)) = \text Z(n, F)$.

**Cor:** $\text Z(n, F) \trianglelefteq \text{GL}(n, F)$. 

The group when we consider $\text{GL}(n, F)/\text Z(n, F)$ is called the [[projective linear group]].

# General Linear Group over $\Bbb F_p$

**Th:** Th order of the linear group $\text{GL}(n, \Bbb F_p)$ is $$|\text{GL}(n, \Bbb F_p)| = \prod_{k <n} (p^n -p^k). $$We see that if $V$ is an $\Bbb F_p$-vector space of dimension $n$, then we see that there's a natural action of $\text{GL}(V)$ on $V$. Since $\text{GL}(n, \Bbb F_p) \cong \text{GL}(V)$, there's also a natural action of $\text{GL}(n, \Bbb F_p)$ on $V$ if we consider $\beta$ as an ordered base of $V$. Let $A\in \text{GL}(n, \Bbb F_p)$ and $v\in V$, then $A\cdot v := T_A v$, where $T_A$ is the linear transformation associated to $A$ on the ordered base $\beta$. 

For this action, we can calculate its orbits:
- If $v = 0$, then $\text{orb}_{G}(v) = \set{0}$.
- If $v\neq 0$, the $\text{orb}_G(v) = V\setminus\set{0}$, and $|\text{orb}_G(v)| = p^n -1$.

For this action, we can calculate its stabilizers:
- If $v = 0$, then $G_v = G$.
- If $v\neq 0$, the $\text{orb}_G(v) = V\setminus\set{0}$, and $|G_v| = |\text{GL}(n-1, \Bbb F_p)| p^{n-1}$.

# General Linear Group over $\Bbb R$

We have that $\text{GL}(n, \Bbb R)$ has extra properties. In particular we have that $\text{GL}(n, \Bbb R) = \det^{-1}[\Bbb R\setminus\{0\}]$, meaning is an open set of $\Bbb R^{n \times n}$. Then we have that as an open subset of $\Bbb R^{n \times n}$, it is a manifold. It is fairly easy to prove that $\mu$ (matrix multiplication) and $\iota$ (matrix inverse) are $\mathcal C^\infty$. Meaning that $\text{GL}(n, \Bbb R)$ is an Lie group. 

Let $\det: \text{GL}(n, \Bbb R) \to \Bbb R$ be the determinant map. The tangent space $T_I(\text{GL}(n, \Bbb R))$ to $\text{GL}(n, \Bbb R)$ at the identity $I$ is the vector space $\mathcal M_n(\Bbb R)$. 

**Prop:** If $V$ is a finite-dimensional real or complex vector space then there's a Lie group isomorphism $\text{GL}(V) \cong \text{GL}(n, \Bbb R)$ or $\text{GL}(n, \Bbb C)$.  

**Prop:** For any $X \in \mathcal M_n(\Bbb R)$, $d(\det)_I: \mathcal M_n(\Bbb R) \to \Bbb R$, $d(\det)_I (X) = \text{tr}(X)$. 

**Prop:** For any $X\in \mathcal M_n(\Bbb R)$, $d(\det)_A : \mathcal M_n(\Bbb R) \to \Bbb R$ ,$d(\det)_A(X) = (\det A)(\text{tr}(X))$. 

**Prop:** $Z(\text{GL}(n, \Bbb R)) = \{\lambda I \mid \lambda \in \Bbb R^\times\} \cong \Bbb R^\times$. 

**Prop:** Let $\phi: \text{GL}(2n+1, \Bbb R) \to \text{SL}(2n+1, \Bbb R) \times \Bbb R^\times$, defined as $\phi(A) = ((\det A)^{-1/(2n+1)} A, \det A)$. Then $\phi$ is a Lie group isomorphism. Meaning that $\text{GL}(2n+1, \Bbb R) \cong \text{SL}(2n+1, \Bbb R) \times \Bbb R^\times$.

**Prop:** $Z(\text{GL}(2n, \Bbb R)) \not\cong  Z(\text{SL}(2n, \Bbb R)\times \Bbb R^\times)$. Meaning that $\text{GL}(2n, \Bbb R)) \not\cong  \text{SL}(2n, \Bbb R)\times \Bbb R^\times$.

**Prop:** $\text{GL}(n, \Bbb R) \cong \text{SL}(n,\Bbb R)\rtimes \Bbb R^\times$, we can think of this as the [[Lie Group Actions#Semidirect Products|Semidirect Product of Lie Groups]]. 

The subset $\text{GL}^+(n, \Bbb R)\subseteq \text{GL}(n, \Bbb R)$ consisting of real $n\times n$ matrices with positive determinants is a subgroup. It is an open subset of $\text{GL}(n, \Bbb R)$ by continuity of the determinant, thus it is an embedded Lie subgroup of dimension $n^2$.

We would like to consider the Lie algebra of $\text{GL}(n, \Bbb R)$. Since $T_{I_n} \text{GL}(n, \Bbb R)$ can be identifies with $\text{GL}(n, \Bbb R)$, then the Lie algebra of $\text{GL}(n, \Bbb R)$ is itself. To make the distinction that is equipped with the bracket commutator of matrices we denote it as ${\frak gl}(n,\Bbb R)$. 

**Prop:** Since $\det: \text{GL}(n,\Bbb R) \to \Bbb R^\times$ is a Lie group homomorphism, then its induced Lie algebra homomorphism is $\text{tr}: {\frak gl}(n.\Bbb R) \to \Bbb R$. 

**Prop:** Let $A\in {\frak gl}(\Bbb R, n)$, then we have $$\det e^A = e^{\text{tr }A}.$$This is immediate from the properties of the [[The Exponential Map on Lie Groups|exponential map]]. This implies that the image of $\exp : \mathfrak{gl}(n,\Bbb R) \to \text{GL}(n, \Bbb R)$ is contained in $\text{GL}^+(n, \Bbb R)$.

**Prop:** Suppose $A\in \text{GL}(n, \Bbb R)$ is of the form $e^B$ for some $\mathfrak{gl}(n, \Bbb R)$. Then $A$ has a square root in $\text{GL}(n ,\Bbb R)$, meaning there is a matrix $C\in \text{GL}(n, \Bbb R)$ such that $C^2 =A$. 

**Prop:** The connected components of $\text{GL}(n,\Bbb R)$ are $\text{GL}^+(n, \Bbb R)$ and $\text{GL}^-(n, \Bbb R)$.

**Prop:** $\text{GL}^+(n,\Bbb R)$ is diffeomorphic to $\text{SO}(n) \times \Bbb R^{n(n+1)/2}$ and to $\text{SO}(n) \times \text{T}^+(n,\Bbb R)$. 

**Prop:** Let $\lambda$ be the Lebesgue measure on $\Bbb R^{n^2}$. We see that $$\mu(A) = \int_A \frac1{|\det X|^n} \, \lambda (dX) $$defines a left and right [[Haar measure ]]on $\text{GL}(n, \Bbb R)$. Thus, $\text{GL}(n, \Bbb R)$ is unimodular. We get that the Radon-Nykodim derivative is $$\frac{d\mu}{d\lambda}(X) = \frac1{|\det X|^n} .$$

# General Linear Group over $\Bbb C$

Define a map $\beta: \text{GL}(n, \Bbb C) \to \text{GL}(2n, \Bbb R)$ by replacing each complex matrix entry $a+bi$ with the $2\times 2$ block $\begin{pmatrix} a & -b \\ b & a\end{pmatrix}$:  $$\beta \begin{pmatrix}
a_1^1+ ib_1^1 & \dots &a_1^n +ib^n_1 \\
\vdots &&\vdots \\
a_n^1+ ib_n^1 & \dots &a_n^n +ib^n_n
\end{pmatrix} =  \begin{pmatrix}
a_1^1 & -b_1^1 & \dots &a_1^n & -b^n_1 \\
b_1^1& a_1^1 & \dots & b_1^n & a^n_1 \\
\vdots &\vdots&&\vdots&\vdots \\
a_n^1 & -b_n^1 & \dots &a_n^n & -b^n_n \\
b_n^1& a_n^1 & \dots & b_n^n & a^n_n \\
\end{pmatrix}$$We can see that $\beta$ is an injective Lie group homomorphism whose image is a closed Lie subgroup of $\text{GL}(2n, \Bbb R)$. Thus $\text{GL}(n, \Bbb C)$ is isomorphic to this Lie subgroup of $\text{GL}(2n, \Bbb R)$. 

**Prop:** Let us consider the evaluation map $\varepsilon: \text{Lie}(\text{GL}(n, \Bbb C)) \to T_{I_n} \text{GL}(n, \Bbb C)$, and the usual identification between tangent spaces to an open subset of a vector space and the vector space itself $\varphi: T_{I_n} \text{GL}(n, \Bbb C) \to {\frak gl}(n, \Bbb C)$. The composition of these maps yield a Lie algebra isomorphism between $\text{Lie}(\text{GL}(n, \Bbb C))$ and the matrix algebra ${\frak gl}(n, \Bbb C)$, i.e., $\varphi \circ \varepsilon: \text{Lie}(\text{GL}(n, \Bbb C)) \to {\frak gl}(n, \Bbb C)$ is a Lie algebra isomorphism. 

**Prop:** We can ge that $\text{GL}(n,\Bbb R)$ is diffeomorphic to $\text O(n) \times \text T^+(n, \Bbb R)$, where $\text T^+(n, \Bbb R)$ is the Lie group of $n\times n$ upper triangular real matrices with positive diagonal entries. In particular, we get the diffeomorphism $\text{GL}(n,\Bbb R) \cong \text{SO}(n) \times \text T^+(n, \Bbb R)$. 

**Prop:** $\text{GL}(n, \Bbb C) \cong \text{SL}(n,\Bbb C)\rtimes \Bbb C^\times$, we can think of this as the [[Lie Group Actions#Semidirect Products|Semidirect Product of Lie Groups]]. 

**Prop:** $\text{GL}(n,\Bbb C)$ is diffeomorphic to $\text U(n) \times \Bbb R^{n^2}$.