---
tags:
  - RiemannianGeometry
---
Subjects: [[Riemannian Geometry]], [[Differential Geometry]]
Links: [[The Tangent Bundle of a Smooth Manifold]], [[Riemannian Metrics on Smooth Manifolds]], [[Fibre Bundles on Smooth Manifolds]], [[Embedded Smooth Submanifolds]]

**Def:** For a Riemannian manifold $(M, g)$ with or without boundary, we define the *unit tangent bundle* to be the subset $UTM \subseteq TM$ consisting of unit vectors: $$UTM := \{(p, v)\in TM \mid \|v\|_g = 1\}. $$
We see that the unit tangent bundle is an example of a fibre bundle with model fibre $\Bbb S^{n-1}$, where $n$ is the dimension of the the Riemannian manifold. 

**Prop:** If $(M, g)$ is a Riemannian manifold with or without boundary, its unit tangent bundle $UTM$ is a smooth properly embedded codimension-$1$ submanifold with boundary in $TM$, with $\partial(UTM) = \pi^{-1}[\partial M]$, where $\pi: UTM\to M$ is the canonical projection. The unit tangent bundle is connected iff $M$ is connected, and compact iff $M$ is compact.