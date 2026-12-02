---
tags:
  - HarmonicAnalysis
---
Subjects: [[Harmonic Analysis]]
Links: [[Haar Measure]], [[Convolution on Locally Compact Groups]], [[Local Compactness]], [[Fourier Analysis on Finite Abelian Groups]], [[Topological Groups]], [[Characteristic Function of Distribution]]

For the rest of this note, $\Bbb S^1$ denotes the circle group.

**Def:** Let $G$ be a locally compact abelian group. The *Pontryagin dual* of $G$ is the group $\widehat G$ of continuous group homomorphisms from $G$ to the circle group $\Bbb S^1$. That is $$\widehat G := \text{Hom}(G, \Bbb S^1). $$We endow $\widehat G$ with the topology given by the [[The Compact-Open Topology|compact-open topology]] on the space of all continuous functions from $G$ to $\Bbb S^1$. 

**Prop:** If $G$ is a locally compact abelian group, then $\widehat G$ is also a locally compact abelian group.

The dual group of a locally compact abelian group is used as the underlying space for an abstract version of the Fourier transform.

**Def:** If $f\in L^1(G)$, then the Fourier transform is the the function $\hat f$ on $\widehat G$ defined by $$\widehat f(\chi) := \int f(x)\overline{\chi(x)}\, d\mu(x)$$where the integral is relative to a Haar measure on $G$. This is also denoted $(\mathcal Ff)(\chi)$. Note the Fourier transform depends on the choice of Haar measure. 

**Prop:** Let $G$ be a locally compact abelian group, then we see that Fourier Transform $\mathcal F: L^1(G) \to \mathcal C_0(\widehat G)$. 

**Fourier Inversion Formula for $L^1$-Functions:** For each Haar measure $\mu$ on $G$ there is a unque Haar measure $\nu$ on $\widehat G$ such that $f\in L^1(G)$ and $\widehat f\in L^1(G)$, we have $$f(x) = \int \widehat f(\chi)\chi(x)\, d\nu(\chi)\qquad \mu\text{-almost everywhere}. $$If $f$ is continuous then this identity holds for all $x$. 

**Prop:** Let $G$ be a locally compact abelian group. If $f, g\in L^1(G)$, then $$\mathcal F(f*g)(\chi) = \mathcal Ff(\chi)\cdot\mathcal Fg(\chi). $$

**Def:** Let $G$ be a locally compact abelian group, and let $M(G)$ be the Banach algebra of bounded Radon measures on $G$. The *Fourier-Stieltjes transform* of a measure $\mu\in M(G)$ is the function $\widehat \mu: \widehat G \to\Bbb C$ given by $$\widehat \mu(\chi) := \int \overline{\chi(x)}\, d\mu(x) \qquad \text{for all }\chi\in \widehat G. $$

**Prop:** Let $G$ be a locally abelian group, and let $M(G)$ be the Banach algebra of bounded Radon measures on $G$. If $\mu, \nu\in M(G)$, then $$\widehat{\mu*\nu}(\chi) = \widehat\mu(\chi) \cdot \widehat\nu(\chi). $$
