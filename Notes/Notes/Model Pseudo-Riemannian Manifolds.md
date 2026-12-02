---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Pseudo-Riemannian Metrics on Smooth Manifolds|Pseudo-Riemannian Manifolds]], [[Rn|Euclidean Spaces]], [[Spheres in Rn]], [[Hyperbolic Spaces]], [[Homogeneous Riemannian Manifolds]], [[Smooth Riemannian Submersions]]

For nonnegative integers $r$ and $s$, we define the *psuedo-Euclidean space of signature $(r, s)$* denoted by $\Bbb R^{r,s}$, with standard coordinates denoted $(x^1,\dots, x^r, y^1,\dots, y^s)$, and with the psuedo-Riemannian metric $\bar q^{(r,s)}$ defined by $$\bar q^{(r,s)} := \sum_{i = 1}^r (dx^i)^2 - \sum_{i = 1}^ s (dy^i)^2.$$
There are also pseudo-Riemannian analogues of the spherical and hyperbolic metrics. For nonnegative integers $r$ and $s$ and a positive real number $R$, we define the *pseudosphere* $(\Bbb S^{r, s}(R), \mathring q^{(r, s)}_R)$  and the *pseudohyperbolic space* $(\Bbb H^{r,s}(R), \check q^{(r, s)}_R)$ as follows. As manifolds, $\Bbb S^{r,s}(R)\subseteq \Bbb R^{r+1, s}$ and $\Bbb H^{r, s+1}(R)\subseteq \Bbb R^{r, s+1}$ are defined as follows $$\begin{align*}
\Bbb S^{r, s}(R) &:=\left\{(x, y)\in\Bbb R^{r+1, s} \mid (x^1)^2 + \dots+ (x^{r+1})^2- (y^1)^2-\dots - (y^s)^2 = R^2  \right\} \\
\Bbb H^{r, s}(R) &:=\left\{(x, y)\in\Bbb R^{r, s+1} \mid (x^1)^2 + \dots+ (x^{r})^2- (y^1)^2-\dots - (y^{s+1})^2 = -R^2  \right\}. \\
\end{align*}
$$The metrics are the ones induced from the respective pseudo-Euclidean metrics: $\mathring q^{(r, s)}_R = \iota^* \bar q^{(r+1, s)}$ on $\Bbb S^{r, s}(R)$, and $\check q^{(r,s)}_R = \iota^* \bar q^{(r, s+1)}_R$ on $\Bbb H^{r, s}(R)$.

**Th:** For all $r, s$ and $R$ as above $\Bbb S^{r,s}(R)$ and $\Bbb H^{r,s}(R)$ are pseudo-Riemannian manifolds of signature $(r, s)$.

Although we can extend the notion of homogeneous and isotropic to pseudo-Riemannian manifolds, we need to be a bit more careful when we want to generalise frame-homogeneity. 

**Def:** If $(M, g)$ is pseudo-Riemannian manifold of signature $(r, s)$, let us say that an orthonormal basis for some tangent space $T_p M$ is in *standard order* if the expression for $g_p$ in terms of the dual basis $(\varepsilon^i)$ is $$(\varepsilon^1)^2 + \dots + (\varepsilon^r)^2 - (\varepsilon^{r+1}) - \dots -(\varepsilon^{r+s})^2, $$with all positive terms coming before the negative terms. With this understanding we define $\text O(M)$ to be the set of all standard-ordered orthonormal bases for all tangent spaces to $M$, and we say that $(M, g)$ is *frame-homogeneous* if the isometry group acts transitively on $\text O(M)$. 

**Th:** The group $\text O(r, s)$ acts transitively on $\text O(\Bbb R^{r, s})$, and therefore $\Bbb R^{r, s}$ is frame-homogeneous.

**Th:** The group $\text O(r+1, s)$ acts transitively on $\text O(\Bbb S^{r, s}(R))$, and therefore $\Bbb S^{r, s}(R)$ is frame-homogeneous.

**Th:** The group $\text O(r, s+1)$ acts transitively on $\text O(\Bbb H^{r, s}(R))$, and therefore $\Bbb H^{r, s}(R)$ is frame-homogeneous.

**Def:** In the particular case of signature $(n, 1)$, the Lorentz manifolds $(\Bbb S^{n, 1}(R), \mathring q_R^{(n ,1)})$ and $(\Bbb H^{n, 1}(R), \check q_R^{(n,  1)})$ are called the *de Sitter space of radius $R$* and the *anti-de Sitter space of radius $R$*, respectively.

**Prop:** For all positive integers $r$ and $s$ and every real number $R>0$, both the pseudohyperbolic space $\Bbb H^{r,s}(R)$ and the psuedosphere $\Bbb S^{s,r}$ are diffeomorphic to $\Bbb R^r\times\Bbb S^s$. 

**Prop:** Let $(\Bbb K^r(R), \check g_R)$ be the $r$-dimensional ball of radius $R$ with Beltrami-Klein metric, and let $\widetilde{\Bbb H}^{r, 1}(R)$ be the product of $\Bbb K^r(R)\times \Bbb R$ with the pseudo-Riemannian warped product metric $$q = \check g_R \oplus - (f^2dt^2), $$where $f: \Bbb K^r(R) \to \Bbb R^+$ is given by  $$f(w) := \frac{R^2}{\sqrt{R^2-\|w\|^2}}.$$Define $F:\widetilde{\Bbb H}^{r, 1}(R) \to \Bbb R^{r,2}$ by $$F(w,t) := \frac 1{\sqrt{R^2-\|w\|^2}}(Rw, R^2\cos t,R^2\sin t).$$Then, the image of $F$ is the anti-de Sitter space $\Bbb H^{r, 1}(R)$, and $F$ define a pseudo-Riemannian covering of $\Bbb H^{r, 1}(R)$ and $F$ defines a pseudo-Riemannian covering of $(\Bbb H^{r, 1}(R), \check q_R^{(r, 1)})$ by $(\widetilde{\Bbb H}^{r, 1}(R), q)$.

**Remark:** We have extended the notions of warped product metric and Riemannian coverings to the psuedo-Riemannian case in the obvious ways. We see by our proposition that $\Bbb H^{r, s}(R)$ is simply connected when $s\ge 2$, but $\Bbb H^{r, 1}$ is not. This shows that $(\widetilde{\Bbb H}^{r, 1}, q)$, called *universal anti-de Sitter space of radius $R$*, is the universal pseudo-Riemannian covering of $(\Bbb H^{r, 1}(R), \check q_R^{(r, 1)})$. 