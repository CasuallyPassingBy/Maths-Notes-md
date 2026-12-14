---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]]
Links: [[Rn]], [[Pseudo-Riemannian Metrics on Smooth Manifolds|Pseudo-Riemannian Manifolds]], [[Conformally Related Riemannian Metrics]], [[Indefinite Orthogonal Group]], [[Homogeneous Riemannian Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]]

For each $n \ge 1$ and each $R > 0$ we will define a frame-homogeneous Riemannian manifold $\Bbb H^n(R)$, called *hyperbolic space of radius $R$*. There are four equivalent models of the hyperbolic spaces, each of which is useful in certain contexts. 

**Th:** Let $n$ be an integer greater than $1$. For each fixed $R>0$, the following Riemannian manifolds are all mutually isometric.
- *Hyperboloid Model:* $\Bbb H^n(R)$ is the submanifold of Minkowski space $\Bbb R^{n,1}$ defined in standard coordinates $(x^1,\dots, x^n, y)$ as the 'upper sheet' $\{y>0\}$ of the two-sheeted hyperboloid $$(x^1)^2+ \dots + (x^n)^2 - y^2 =-R^2,$$with the induced metric $$\check g_R = \iota^*\bar q,$$where $\iota:\Bbb H^n(R) \to \Bbb R^{n, 1}$ is inclusion, and $\bar q := \bar q^{(n, 1)}$ is the Minkowski metric: $$\bar q := (dx^1)^2+\dots + (dx^n)^2 - (dy)^2. $$
- *Beltrami-Klein Model:* $\Bbb K^n(R)$ is the ball radius $R$ centred at the origin in $\Bbb R^n$, with the metric given in coordinates $(w^1,\dots, w^n)$ by $$\check g_R := R^2 \frac{(dw^1)^2+\dots + (dw^n)^2}{R^2-\|w\|^2}+ R^2\dfrac{(w^1dw^1+\dots+w^ndw^n)^2}{(R^2-\|w\|^2)^2}.$$
- *Poincaré Ball Model:* $\Bbb B^n(R)$ is the ball of radius $R$ centred at the origin in $\Bbb R^n$, with the metric given in the coordinates $(u^1,\dots, u^n)$ by $$\check g_R = 4R^4 \frac{(du^1)^2+\dots + (du^n)^2}{(R^2-\|u\|^2)^2} .$$
- *Poincaré Half-Space Model:* $\Bbb U^n(R)$ is the upper half-space in $\Bbb R^n$ defined in coordinates $(x^1,\dots, x^{n-1}, y)$ by $\Bbb U^n(R) = \{(x, y) \mid y >0\}$, endowed with the metric $$\check g_R := R^2 \frac{(dx^1)^2+\dots+ (dx^{n-1})^2+dy^2}{y^2} .$$
We use various isometries:
- $c: \Bbb H^n(R) \to \Bbb K^n(R)$ is called the *central projection* from the hyperboloid to the ball. For any $P\in (x^1,\dots, x^n, y)\in\Bbb H^n(R)$, we set $c(P) = w\in \Bbb K^n(R)$, where $W = (w, R)\in \Bbb R^{n,1}$ is the point where the line from the origin to $P$ intersects the hyperplane $\{(x, y)\mid y = R\}$. It is given by the formula $$c(x, y) = \frac{Rx}{y}. $$We see that the inverse is $$c^{-1}(w) = \left(\frac{Rw}{\sqrt{R^2-\|w\|^2}}, \frac{R^2}{\sqrt{R^2-\|w\|^2}}\right).$$
- $\pi: \Bbb H^n \to \Bbb B^n(R)$ from the hyperboloid to the ball, called the *hyperbolic stereographic projection.* Let $S \in\Bbb R^{n, 1}$ denote the point $S := (0,\dots, 0, R)$. For any $P = (x^1, \dots, x^n, y)\in\Bbb H^n(R)$, set $\pi(P) = u\in \Bbb B^n(R)$, where $U =(u, 0)\in \Bbb R^{n,1}$ is the point where the line through $S$ and $P$ intersects the hyperplane $\{(x, y)\mid y = 0\}$. We see that $\pi$ is given by $$\pi(x, y) = \frac{Rx}{R+y}. $$We can calculate its inverse and see that $$\pi^{-1}(u) =\left(\frac{2R^2 u}{R^2-\|u\|^2}, R\frac{R^2+\|u\|^2}{R^2-\|u\|^2}\right).$$
- $\kappa: \Bbb U^n(R) \to \Bbb B^n(R)$ is called the *generalised Cayley transform*. it is inspired by the classical *Cayley transform:* $$\kappa(z) = iR \frac{z-iR}{z+iR}. $$We see that it is $\kappa$ is a complex-analytic diffeomorphism. We can generalise this idea by separating $x$ into real and complex imaginary parts, we can also write this in real terms as $$\kappa(x, y) = \left(\frac{2R^2x}{\|x\|^2+ (y+R)^2}, R \frac{\|x\|^2+|y| - R^2}{\|x\|^2+ (y+R)^2} \right).$$This same formula makes sense in any dimension $n$ if we interpret $x$ to mean $(x^1,\dots, x^n)$, and we see that it easy to see that the upper half-space $\{y> 0\}$ into the ball of radius $R$. We can calculate the inverse is $$\kappa^{-1}(u,v) = \left(\frac{2R^2u}{\|u\|^2+(v-R)^2}, R, \frac{R^2-\|u\|^2-v^2}{\|u\|^2+ (v-R)^2}\right). $$
**Def:** We often use the notation $\Bbb H^n(R)$ to refer to any one of the Riemannian manifolds above, and $\check g_R$ to refer to the corresponding metric; the special case $R= 1$ is denoted by $(\Bbb H^n, \check g)$ and is called simply *hyperbolic space*, or in the $2$-dimensional case, the *hyperbolic space.*

**Cor:** Each hyperbolic space is locally conformally flat. 

**Remark:** Throughout this section, $\text{O}_+(n, 1)$ denotes our custom notation for the [[Indefinite Orthogonal Group|orthochronous indefinite orthogonal group]].

**Prop:** The group $\text O_+(n, 1)$ acts transitively on $\text O(\Bbb H^n(R))$, and therefore $\Bbb H^n(R)$ is frame-homogeneous. 

**Prop:** We see that $(\Bbb H^n(R), \check g_R)$ is isometric to $(\Bbb H^n, R^2\check g)$ for each $R>0$.

**Prop:** 
- Let $\Bbb U^2$ denote the upper half-plane model of the hyperbolic plane, with metric $\check g = (dx^2+ dy^2)/y^2$. We can regard $\Bbb U^2$ of the complex plane with coordinate $z = x+iy$, and let  $$A \cdot z = \frac{az+b}{cz+d},$$where $A\in \text{SL}(2, \Bbb R)$. Then this action is smooth, transitive, orientation preserving, and isometric of $\text{SL}(2,\Bbb R)$ on $(\Bbb U^2, \check g)$. 
- Let $\Bbb B^2$ denote the Poincaŕe disk model of the hyperbolic plane of radius $1$ with the metric $\check g = (du^2+dv^2)/(1-(u^2+v^2))^2$, and let $G\subseteq \text{GL}(2, \Bbb C)$ be the subgroup defined by $$G :=\left\{\left.\begin{pmatrix}\alpha&\beta\\\bar\beta &\bar\alpha \end{pmatrix}\; \right\rvert\; \alpha,\beta\in \Bbb C, |\alpha|^2-|\beta|^2> 0\right\}.$$Regarding $\Bbb B^2$ as a subset of the complex plane with coordinate $z = u+iv$, let $G$ act on $\Bbb B^2$ by  $$\begin{pmatrix}\alpha &\beta\\\bar\beta&\bar\alpha\end{pmatrix} \cdot z = \frac{\alpha z+\beta}{\bar\beta z+\bar \alpha}. $$This defines a smooth, transitive, orientation-preserving, and isometric action of $G$ on $(\Bbb B^2, \check g)$. 

**Prop:** Let $\Bbb U^n$ be the upper half-space as defined above. We can regard $\Bbb U^n$ as a Lie group by identifying each point $(x, y) = (x^1,\dots, x^{n-1}, y) \in \Bbb U^n$ with an invertible $n\times n$ matrix as follows: $$(x, y)\quad \longleftrightarrow \quad \begin{pmatrix}I_{n-1} & 0 \\ x^\top & y\end{pmatrix},$$where $I_{n-1}$ is the $(n-1)\times(n-1)$ identity matrix. It is fairly easy to see that the identity is $(0,  1)$. Let us note that $(a, b) \cdot (x, y) = (a +bx, by)$. Let us notice that $\Bbb U^n$ is really just ${\Bbb R^{n-1} \rtimes_\phi \Bbb R^+}$, where $\phi: \Bbb R^+ \to \text{Aut}(\Bbb R^{n-1}) = \text{GL}(n-1, \Bbb R)$, defined by $\phi(y) = yI_{n-1}$ or $\phi(y)(x) = yx$. We can calculate the inverse of $(x, y)$ to be $(-x/y, 1/y)$. Lastly, the $(\Bbb U^n, \check g_R)$ the Poincare half space model of hyperbolic space is a Lie group with a left-invariant metric, but does not admit any bi-invariant metrics.

**Prop:** A nonconstant curve in a hyperbolic space is a maximal geodesic iff it is a constant-speed embedding of $\Bbb R$ whose image is one of the following:
- *Hyperboild model:* The intersection of $\Bbb H^n(R)$ with a $2$-dimensional linear subspace of $\Bbb R^{n,1},$ called a *great hyperbola*.
- *Beltrami-Klein model:* The interior of a line segment whose endpoints both lie on $\partial \Bbb K^n(R)$.
- *Ball model:* Interior of a diameter of $\Bbb B^n(R)$, or the intersection intersection of $\Bbb B^n(R)$ with a Euclidean circle that intersects $\partial \Bbb B^n(R)$ orthogonally.
- *Half-space model:* Intersection of $\Bbb U^n(R)$ with one of the following: a line parallel to the $y$-axis or an Euclidean circle with centre on $\partial \Bbb U^n(R)$.
Every hyperbolic space is geodesically complete.

**Th:** We see that $\text{Iso}(\Bbb H^n(R), \check g_R) = \text O_+(n, 1)$. We see that for each point $p\in \Bbb H^n(R)$, the isotropy group at $p$ is a subgroup isomorphic to $\text O(n)$. 

**Th:** If $U$ is an open subset of $\Bbb H^n(R)$, and $\varphi: U \to \Bbb H^n(R)$ is a local isometry, then $\varphi$ is the restriction to $U$ of an element of $\text O_+(n,1)$. 

**Prop:** Let $n \in \Bbb N^+$ and $R>0$. We see that the Riemannian distance between any two points in the Poincaré ball model $(\Bbb H^n(R), \check g_R)$ of hyperbolic space of radius $R$ is given by $$d_{\check g_R}(p, q) = R\ \text{arcosh}\ \left(1+ \frac{2R^2\|p-q\|^2}{(R^2-\|p\|^2)(R^2-\|q\|^2)}\right), $$where $\|\cdot \|$ represents the Euclidean norm in $\Bbb R^n$. 