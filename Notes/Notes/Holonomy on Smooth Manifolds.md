---
tags:
  - DifferentialGeometry
---
Subjects: [[Differential Geometry]]
Links: [[Geodesics and Parallel Transport on Smooth Manifolds]], [[The Levi-Civita Connection on Riemannian Manifolds]], [[Homotopy]], [[Fundamental Group of a Topological Space]], [[Orthogonal Group]]

**Def:** Let $M$ be a connected smooth manifold and $p \in M$, and $\nabla$ be an affine connection on $M$. An *admissible loop based at* $p$ is an admissible curve $\gamma: [a,b]\to M$ such that $\gamma(a) = \gamma(b) = p$. For each such loop $\gamma$, let $P^\gamma$ denote the parallel transport operator $P^\gamma_{ab}: T_p M \to T_p M$ along $\gamma,$ and let $\text{Hol}(p) \subseteq \text{GL}(T_p M)$ denote the set of all automorphisms of $T_p M$ obtained in this way: $$\text{Hol}(p) := \{P ^\gamma\mid\gamma \text{ is an admisible loop based at }p\}. $$
In the special case where $(M, g)$ is a Riemannian or psuedo-Riemannian manifold, we use the the Levi-Civita connaction.

**Prop:** If $(M,g)$ is a Riemannian or psuedo-Riemannian manifold, then $\text{Hol}(p)$ is a subgroup of $\text O(T_p M)$, and it is called the *holonomy group at $p$.*

**Def:** Let $\text{Hol}^0(p)\subseteq \text{Hol}(p)$ denote the subset obtained by restricting to loops that are path-homotopic to the constant loop.

**Prop:** We see that $\text{Hol}^0(p) \trianglelefteq \text{Hol}(p)$.

**Prop:** Let $M$ be a connected smooth manifold, and $\nabla$ and affine connection. Given $p, q\in M$ there is an isomorphism of $\text{GL}(T_p M)$ with $\text{GL}(T_q M)$ that takes $\text{Hol}(p)$ to $\text{Hol}(q)$.

**Prop:** Let $M$ be a connected smooth manifold, and $\nabla$ and affine connection. $M$ is orientable iff $\text{Hol}(p) \subseteq \text{GL}^+(T_p M)$. In the special case where $(M, g)$ is a Riemannian or Pseudo-Riemannian manifold, then $M$ is orientable iff $\text{Hol}(p)\subseteq \text{SO}(T_p M)$. 

**Prop:** If $(M,g)$ is a Riemannian or psuedo-Riemannian manifold, then $g$ is flat iff $\text{Hol}^0(p)$ is the trivial group for some $p\in M$. 