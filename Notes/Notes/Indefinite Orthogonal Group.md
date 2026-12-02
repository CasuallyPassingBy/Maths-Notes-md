---
tags:
  - GroupTheory
aliases:
  - Generalised Orthogonal Group
  - Pseudo-Orthogonal Group
---
Subjects: [[Group Theory]], [[Differential Geometry]]
Links: [[Orthogonal Group]], [[Pseudo-Riemannian Metrics on Smooth Manifolds|Pseudo-Riemannian Manifolds]]

Let $p, q<\omega$. 

Consider the $(p+q)\times (p+q)$ diagonal matrix $I_{p,q}$ given by $$I_{p,q} = \mathrm{diag}(\underbrace{1,\ldots,1}_{p},\underbrace{-1,\ldots,-1}_{q}).$$We define a symmetric bilinear form $[\cdot, \cdot]_{p,q}$ on $\Bbb R^{p+q}$ by the formula $$[x, y]_{p, q} = \sum_{i = 1}^p x_i y_i -\sum_{i = 1}^q x_{p+i}y_{p+i} = x^\top I_{p,q} y$$We now denote the space to be $\Bbb R^{p,q}$, instead of $\Bbb R^{p+q}$.

**Def:** We define $\text O(p, q)$ to the group of $(p+q)\times (p+q)$ matrices that preserve this bilinear form: $$\text O(p,q ) := \{ A \in \text{GL}(n, \Bbb R) \mid [Ax, A_y]_{p,q} = [x, y]_{p,q} \forall x, y\in\Bbb R^{p,q}\}. $$We call $\text O(p, q)$ the indefinite orthogonal group.

More explicitly, $\text O(p, q)$ consists of matrices $A$ such that $$I_{p,q}A^\top I_{p,q} = A^{-1}, \quad \text{or equivalently}\quad A^\top I_{p,q}A = I_{p,q}.$$
We also consider a natural subgroup $\text{SO}(p, q) := \text O(p, q) \cap \text{SL}(p+q, \Bbb R)$, called the *special indefinite orthgonal group*. 

We see that $\text O(p,q )$ is the natural analogue of the orthogonal group for $\Bbb R^{p,q}$ equipped with its corresponding psuedo-Riemannian metric.

For this exact reasoning, $\text O(1,3)$ is called the *Lorentz group* as 

There's a natural way to study matrices in $\text O(p, q)$. If $L \in \text O(p,q )$, then $$L = \begin{pmatrix}A & B \\ C &D\end{pmatrix} $$where:
- $A$ is a $p\times p$ block,
- $B$ is a $p\times q$ block,
- $C$ is a $q\times p$ block,
- $D$ is a $q\times q$ block.

**Def:** One special subgroup that arises from $\text O(p,q)$ that isn't present on the orthogonal group, is the *orthochronous indefinite orthogonal group.* We define $$\text O^+(p, q) := \left\{\left.\begin{pmatrix}A&B\\ C&D\end{pmatrix}\in \text O(p, q)\; \right\rvert\; \det A>0 \right\}.$$
This group acts on $\Bbb R^{p,q}$ by preserving the pseudo-Riemannian metric and by not changing the orientation of $\Bbb R^p$. 

In light of the lack of notation for this subgroup, i decided to consider it.

**Def:** I define  $$\text O_+(p, q) := \left\{\left.\begin{pmatrix}A&B\\ C&D\end{pmatrix}\in \text O(p, q)\; \right\rvert\; \det D>0 \right\}. $$Analogously, this group acts on $\Bbb R^{p,q}$ by preserving the pseudo-Riemannian metric, but, instead of not changing the orientation of $\Bbb R^p$, it preserves the orientation of $\Bbb R^q$. I decided to call this subgroup the *complementary orthochronous orthogonal group.* 

**Def:** We define the *special orthochronous indefinite orthogonal group* as a subgroup $\text O(p,q)$ by$$\text{SO}^+(p,q) :=\left\{\left.\begin{pmatrix}A&B\\ C&D\end{pmatrix}\in \text O(p, q)\; \right\rvert\; \det A>0,  \right\}  $$

**Prop:** Let $0< p, q<\omega$. Define the block-exchange matrix $J$ of size $(p+q) \times (p+q)$ by: $$J := \begin{pmatrix}0& I_q\\ I_p & 0\end{pmatrix}. $$Note that $J = J^{-1} = J^\top$ and that the conjugation swaps the metric matrices such that $J I_{p,q} J = - I_{q, p}$. Then, the map $\Phi:\text O(p,q) \to \text O(q, p)$ given by conjugation $$\Phi(L) = J LJ $$is a canonical group isomorphism. Additionally, $\text O^+(p,q)$ is mapped under $\Phi$ to $\text O_+(q, p)$, and, similarly, $\text O_+(p,q)$ is mapped to $\text O^+(q, p)$.

In our discussion from the subgroups, we see that $\text O^+(p, q)$ must have multiple components. This is because it is not possible for the $p\times p$ block to have zero determinant by the identity$$A^\top A - C^\top C = I_p.$$If $v\in \Bbb R^p\setminus \{0\}$, such that $Av = 0$, then $\|Av\|^2 - \|Cv\|^2 = \|v\|^2$, and $\|Cv\|^2 = -\|v\|^2$ which is a contradiction. Similarly, for the $q\times q$ block. Thus, we see that $\text O^+(p, q)$ and its analogue, where the $p\times p$ block matrix has determinant less than $0$ to be a separation. Additionally, we also have another separation with $\text O_+(p,q)$ and its negative determinant analogue. Lastly, we see that $\text{SO}(p,q)$ and the negative determinant matrices form another separation. This means that at least there should be $4$ components to $\text O(p, q)$. 

If we look at the Lie algebra of $\text O(p, q)$ we see that it is isomorphic to $$\mathfrak o(p,q) := \{A \in \mathfrak{ gl}(p+q,\Bbb R) \mid A^\top I_{p,q} + I_{p,q}A = 0\}· $$
**Prop:** If $0<p, q<\omega$, then $\text O(p, q)$ is non-compact.

$(*)$**Th:** $\text O(p,q)$ has exctly $4$ components, $\text{SO}(p,q)$ has two components, $\text O^+(p,q )$ has two components, $\text O_+(p,q)$ has two componetns, the identity component is $\text{SO}^+(p,q)$, and $\text O(p,q)/\text{SO}(p,q) \cong C_2\times C_2$, the Klein $4$-group. 