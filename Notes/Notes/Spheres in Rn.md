---
tags:
  - DifferentialGeometry
---
Subjects: [[Differential Geometry]], [[Riemannian Geometry]]
Links: [[Smooth Manifolds]], [[Vector Fields on Smooth Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[Geodesics and Parallel Transport on Smooth Manifolds]], 

We define $\Bbb S^n := \{x\in \Bbb R^{n+1} \mid \|x\| = 1\}$. 

Additionally, we can see that $\Bbb B^n := \{x\in \Bbb R^n \mid \|x\| < 1\}$ and $\bar{\Bbb B}^n := \{x\in \Bbb R^n \mid \|x\| \le 1\}$, then we get that $\partial \bar{\Bbb B}^n = \Bbb S^{n-1}$, and $\text{Fr}_{\Bbb R^n}(\Bbb B^n) = \Bbb S^{n-1}$. 

We can see that the [[Quotient Topology#Cones|cone]] $C\Bbb S^n  \cong \bar{\Bbb B}^{n+1}$

Let $N = (0, \dots, 0, 1)$ be the 'north pole' in $\Bbb S^n$, and let $S = -N$ be the 'south pole'. We define the *stereographic projection* $\sigma: \Bbb S^n\setminus\{N\} \to\Bbb R^n$ by $$\sigma (x^1, \dots, x^{n+1}) = \frac{(x^1, \dots, x^n)}{1-x^{n+1}}.$$And let $\tilde \sigma: \Bbb S^n\setminus\{S\}\to \Bbb R^n$ as $\tilde \sigma(x) = -\sigma(-x)$. 

For any $x\in \Bbb S^n \setminus \{N\}$, then $\sigma(x)$ is the point where the line through $N$ and $x$ intersects the linear subspace where $x^{n+1} = 0$, identified with $\Bbb R^{n}$. Similarly, $\tilde \sigma(x)$ is the point where the line through $S$ and $x$ intersects the same subspace. We call $\tilde \sigma$ the *stereographic from the south pole*.

We see that $\sigma$ is bijective, and $$\sigma^{-1}(u^1, \dots, u^n) = \frac{(2u^1, \dots, 2u^n, \|u\|^2-1)}{\|u\|^2+1}.$$
We see that the atlas consisting of two charts $(\Bbb S^n \setminus\{N\},\sigma)$ and $(\Bbb S^n\setminus\{S\}, \tilde \sigma)$ defines a smooth structure on $\Bbb S^n$. The coordinates defined by $\sigma$ or $\tilde \sigma$ are called *stereographic coordinates.* 

We can show that for $\Bbb S^{2n-1} \subseteq \Bbb R^{2n}$ we can define a smooth nowhere vanishing vector field. First, we need to consider a natural identification with $\Bbb C^n$. With this in mind, for every $z\in \Bbb S^{2n-1}$ we define the path $\gamma_z(t) := e^{it}z$. Now, we define the vector field $X_z := \gamma_z'(0)$. We can show it is smooth, and nowhere vanishing by considering $\Bbb S^{2n-1}$ as an embedded submanifold of $\Bbb C^n$. 

We can show that the unit [[Quaternions|quaternions]] are diffeomorphic to $\Bbb S^3$. 

# CW Complexes

- We will construct a regular cell decomposition of $\Bbb S^n$. Since $\Bbb S^0$ is a finite discrete space is already a regular $0$-dimensional cell complex with two cells. We will proceed by induction. Let us suppose that we have constructed a regular cell decomposition of $\Bbb S^n$ with two cells in each dimension. Now consider $\Bbb S^n$ as a subspace of $\Bbb S^{n+1}$ (the subset where $x_{n+2} = 0$), we can see that the open upper and lower hemispheres of $\Bbb S^{n+1}$ are regular $n$-cells whose boundaries lie in $\Bbb S^{n}$. We get the regular cell decomposition of $\Bbb S^n$ with exactly two cells in each dimension $0$ through $n$. Lastly, for $k\le n$, the $k$-skeleton of this complex of $\Bbb S^k$. 
- We can decompose $\Bbb S^n$ in another way, with only one $0$-cell and $n$-cell and no others. The $0$-cell is the north pole $N= (0,\dots, 0, 1)$, and the characteristic map for the $n$-cell is map $q:\bar {\Bbb B}^n\to \Bbb S^n$ which collapses $\partial \bar{\Bbb B}^n$. 

We can continue the construction how we can obtain $\Bbb S^{n+1}$ from $\Bbb S^n$ by attaching two $(n+1)$-cells. If we continue this process inductively, we obtain a finite dimensional CW complex $\Bbb S^\infty = \bigcup_{n <\omega} \Bbb S^n$, with two cells of every dimension. It contains every $\Bbb S^n$ as a skeleton. 

We can think of $\Bbb S^\infty$ as a [[Direct Limits|direct limit]] of all spheres. 

# Symmetries 

Given $R>0$, let $\Bbb S^n(R)$ denote the sphere of radius $R$ centred at the origin in $\Bbb R^{n+1}$, endowed with the metric $\mathring{g}_R$, called the *round metric of radius $R$*, induced from the Euclidean metric $\mathring g_R$, called the *round metric of radius $R$*, induced from the Euclidean metric on $\Bbb R^{n+1}$. When $R = 1$, it is the round metric on $\Bbb S^n$, and we use the notation $\mathring g := \mathring g_1$. 

We can immediately write down a large number of isometries of $\Bbb S^n(R)$ by observing that the linear action of the orthogonal group $\text O(n+1)$ on $\Bbb R^{n+1}$ preserves $\Bbb S^n(R)$ and the Euclidean metric, so its restriction to $\Bbb S^n(R)$ acts isometrically on the sphere. 

**Prop:** The group $\text O(n+1)$ acts transitively on $\text O(\Bbb S^n(R))$, and thus each round sphere is [[Homogeneous Riemannian Manifolds|frame-homogeneous]]. 

A conformal equivalence between $\Bbb R^n$ and $\Bbb S^n(\Bbb R)$ minus a point provided by *stereographic projection* from the north pole. This is the map $\sigma: \Bbb S^n(R) \setminus\{N\}\to \Bbb R^n$ that sends a point $P\in \Bbb S^n(R) \setminus \{N\}$, written $P = (x^1,\dots, x^n, y)$ to $u =(u^1,\dots, u^n)$ is the point where the line through $N$ and $P$ intersects the hyperplane $\{(x, y) \mid y = 0\}$ in $\Bbb R^{n+1}$. Thus $U$ is characterized by the fact $(U-N) = \lambda(P-N)$ for some nonzero scalar $\lambda$. We get the system of equations $$\begin{align*} u^i &= \lambda x^i, \\ -R &= \lambda (y-R).\end{align*} $$Solving the second formula for $\lambda$ and plugging it into the the first equation, we get that following formula for stereographic form the north pole of the sphere of radius $R$:$$\sigma(x, y) = u = \frac{Rx}{R-y}.  $$It follows from this that the $\sigma$ is defined and smooth on all of $\Bbb S^n(R) \setminus \{N\}$. We can calculate the inverse $$\sigma^{-1}(u) := \left(\frac{2R^2 u}{\|u\| + R^2}, R \frac{\|u\|^2-R^2}{\|u\|^2+R^2}\right),$$which by construction maps $\Bbb R^n$ back to $\Bbb S^n(R)\setminus\{N\}$ and shows that $\sigma$ is a diffeomorphism.

**Prop:** Stereographic projection is a conformal diffeomorphism between $\Bbb S^n(R)\setminus\{N\}$ and $\Bbb R^n$. 

**Cor:** Each sphere with a round metric is locally conformally flat. 

**Prop:** We see that $(\Bbb S^n(R), \mathring g_R)$ is isometric to $(\Bbb S^n, R^2\mathring g)$ for each $R>0$.

**Remark:** Throughout this section, $\text{O}_+(n, 1)$ denotes our custom notation for the [[Indefinite Orthogonal Group|orthochronous indefinite orthogonal group]].

**Prop:** Let $\Bbb R^{n,1}$ be the $(n+1)$-Minkowski dimensional soace with coordiantes ${(x, y) = (x^1,\dots, x^n, y)}$ and with Minkowski metric $\bar q^{(n, 1)} = \sum_{i = 1}^n d(x^i)^2 +dy^2$. Let $S\subseteq \Bbb R^{n, 1}$ be the set  $$S = \{(x, y) \mid (x^1)^2+\dots (x^n)^2= y= 1\}. $$The following statements are true.
- $S$ is a smooth submanifold diffeomorphic to $\Bbb S^{n-1}$, and with the induced metric $g =\iota_S^* \bar q^{(n,1)}$ it is isometric to the round unit $(n-1)$-sphere.
- We define an action from $\text O_+(n, 1)$ on $S$. For every $p\in S$, let $\langle p\rangle$ denote the $1$-dimensional subspace of $\Bbb R^{n,1}$ spanned by $p$. Given $A\in \text O_+(n, 1)$, the image set $A[\langle p\rangle]$ is a $1$-dimensional subspace that intersects $S$ in exactly one point, so we define $A\cdot p$ to be the unique point in $S\cap A[\langle p \rangle]$. This action is transitive.
- $\text O_+(n, 1)$ acts by conformal diffeomorphism of $(S, g)$.
- There is Riemannian metric on the sphere that is invariant under the group action described above. 

**Def:** We define a *great circle* on $\Bbb S^n(R)$ to be any subset of the form $\Bbb S^n(R)\cap \Pi$, where ${\Pi\subseteq\Bbb R^{n+1}}$ is a $2$-dimensional linear subspace.

**Prop:** A nonconstant curve on $\Bbb S^n(R)$ is a maximal geodesic iff it is periodic constant-speed curve whose image is a great circle. Thus every sphere is geodesically complete.

**Prop:** There is no neighbourhood of $p\in \Bbb S^2$ that is isometric to an open subset of $(\Bbb R^2, \overline g)$..

**Th:** We see that $\text{Iso}(\Bbb S^n(R), \mathring g_R) = \text O(n+1)$. We see that for each point $p\in \Bbb S^n(R)$, the isotropy group at $p$ is a subgroup isomorphic to $\text O(n)$. 

**Th:** If $U$ is an open subset of $\Bbb S^n(R)$, and $\varphi: U \to \Bbb S^n(R)$ is a local isometry, then $\varphi$ is the restriction to $U$ of an element of $\text O(n+1)$. 

**Prop:** Let $n\in \Bbb N^+$ and $R>0$. We see that the Riemannian distance between any two points $p, q$ in $\Bbb S^n(R)$ with the round metric is given by $$d_{\mathring g_R}(p, q) = R \arccos\left(\frac{\langle p, q\rangle}{R^2}\right), $$where $\langle\cdot,\cdot \rangle$ is the Euclidean inner product in $\Bbb R^{n+1}$. We see that the metric space $(\Bbb S^n(R), d_{\mathring g_R})$ has diameter $\pi R$.