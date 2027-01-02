---
tags:
  - "#CategoryTheory"
---
Subjects: [[Category Theory]]

**Def**: A *category* $\mathsf C$ consists of:
- a class $\text{ob}(\mathsf C)$ of objects
- a class $\text{mor}(\mathsf C)$ of morphisms or arrows
- Two class functions
	- A *domain* or a *source* class function $\text{dom}: \text{mor}(\mathsf C) \to \text{ob}(\mathsf C)$
	-  A *codomain* or a *target* class function $\text{dom}: \text{mor}(\mathsf C) \to \text{ob}(\mathsf C)$
	Which assign to each morphism $f \in \text{mor}(\mathsf C)$ a unique pair of objects $A, B\in \text{ob}(\mathsf C)$ such that $\text{dom}(f)= A$ and $\text{cod}(f) = B$. We write the $f:A \to B$ to indicate that $f$ has domain $A$ and codomain $B$. We use the notation $\text{Hom}_{\mathsf C}(A,B)$ to denote the class of al morphisms from $A$ to $B$.
- A class function called *composition*, denoted as $\circ$, and assigns to each pair of morphisms ${f, g\in \text{mor}(\mathsf C)}$ a composite morphism $g\circ f$ whenever $\text{dom}(g) = \text{cod}(f)$. Composition, must satisfy the following properties:
	- *Identity*: For each object $A\in \text{ob}(\mathsf C)$, there exists an identity morphism $\text{id}_A : A \to A$ such that for every morphism $f: A \to B$ and $g: C\to A$,$$f \circ \text{id}_A = f, \qquad \text{id}_A \circ g = g$$
	- *Associativity:* For any morphisms $f:A \to B$, $g: B \to C$ and $h: C \to D$, we have that: $$h\circ (g\circ f) = (h\circ g) \circ f$$
We say that a category is *small* if $\text{mor}(\mathsf C)$ is a set. Additionally, we say that $\mathsf C$ is *locally small* if for any two objects $A$ and $B$ the class $\text{Hom}_{\mathsf C}(A, B)$ is a set. 

There are several examples for categories:
- $\mathsf{Set}$, the class of [[Set Theory|sets]] and functions.
- $\mathsf{Set}_*$, the class of pointed sets as objects and basepoint preserving functions as morphisms. 
- $\mathsf{Poset}$, the class of [[Orderings|partially ordered]] and monotone-increasing functions.
- $\mathsf{Top}$, the class of all [[topological spaces]] and continuous functions.
- $\mathsf{Top}_*$, the class of all pointed topological spaces and pointed continuous functions. 
- $\mathsf{HTop}$, the class of topological spaces and [[Homotopy|homotopy classes]].
- $\mathsf{HTop}_*$, the class of pointed topological spaces and pointed continuous maps modulo [[Fundamental Group of a Topological Space#^0f8fb7|homotopy relative to the base point]]. 
- $\mathsf{Man}^0$, the class of [[topological manifolds]] and continuous maps.
- $\mathsf{Man}^0_*$, the class of pointed topological manifolds and pointed continuous functions
- $\mathsf{Man}^\infty$, the class of [[Smooth Manifolds|smooth manifolds]] and smooth maps between them.
- $\mathsf{Man}^\infty_*$, the class of pointed smooth manifolds and pointed smooth functions
- $\mathsf{Met}$, the class of [[metric spaces]] and short maps. 
- $\mathsf{VB}$, the class of [[Vector Bundles on Smooth Manifolds]] and smooth bundle maps.}
- $\mathsf{Group}$, the class of [[Group Theory|groups]] and group homomorphisms.
- $\mathsf{Ab}$, the class of [[Groups#^58586b|abelian groups]] and group homomorphism.
- $\mathsf{Vect}_K$, the class of all [[vector spaces]] over a field $K$ and $K$-linear maps.
- Given a ring $R$, $R\mathsf{-Mod}$, the category of all left $R$-modules and $R$-module homomorphism. 
- $\mathsf{Ring}$, the class of [[Rings and Fields]] and ring homomorphisms.
- $\mathsf{Field}$, the class of [[Rings and Fields|Fields]] and field homomorphisms.
- ${\sf Ch}_R$ has chain complexes of $R$-modules as objects and chaing homomorphism as morphisms. 
- $\mathsf{Meas}$, the class of [[Measure Spaces and Measurable Spaces|measure spaces]] and measurable functions. 
- $\mathsf{LIE}$, the class of [[Lie groups]] and Lie group homomorphisms.
- $\mathsf{lie}$, the class of [[Lie Algebras|Lie algebras]] and Lie algebra homomorphisms.
- $\mathsf{CW}$, the class of [[Cell Complexes and CW Complexes|CW complexes]] and continuous maps.
- $\mathsf{Smp}$, the class of [[simplicial complexes]] and simplicial maps.
- $\sf Graph$ has graphs as objects and graph homomorphisms.
- $\sf DirGraph$, objects are directed graphs, whose edges are now depicted as arrows, and morphisms are directed graph homomorphisms, which must preserve sources and targets.

**Examples:**
- For a unital ring $R$, ${\sf Mat}_R$ is the category whose objects are positive integers and in which the set of morphism from $n$ to $m$ is the set of $m\times n$ matrices with values in $R$. Composition is by matrix multiplication  $A: n \to m$ and $B: m \to k$, then ${B\circ A = BA: n \to k}$. 
- A monoid $M$ defines a category $\mathsf BM$ with a single object. The monoid elements are its morphisms, each group element representing a distinct endomorphism of the single object, with composition given by multiplication. The identity element $e\in M$ acts as the identity morphism for the the uniqye object in this category.
- A preorder $(P, \le )$ may be regarded as a category. The elements of $P$ are the objects of the categoty and the theres exists a unique morphism $x\to y$ iff $x\le y$.

**Def:** A category is *discrete* if every morphism is an identity. 

**Def:** In the case of the discrete category with only one object it is called the *terminal category* and can be denoted with $\bf 1$. 

**Def:** An *isomorphism* in a category is a morphism $f: X\to Y$ for which there exists a morphism $g: Y \to X$ so that $g\circ f = \text{id}_X$ and $f\circ g = \text{id}_Y$. The objects $X$ and $Y$ are *isomorphic* whenever there exists an isomorphism between $X$ and $Y$, in whcih case one writes $X\cong Y$. 

An *endomorphism*, a morphism whose domain equal its codomain, that is a isomorphism is called an *automorphism*.

**Prop:** Properties of isomorphisms.
- A morphism can have at most one inverse isomorphism.
- Let be a $f: x\to y$ morphism. If there exists a pair of morphism $g, h: y \rightrightarrows x$ so that ${g\circ f = \text{id}_x}$ and $f\circ h= \text{id}_y$, then ${g = h}$ 

**Def:** A *groupoid* is a category in which every morphism is an isomorphism.

**Def:** For any topological space $X$, its *fundemental groupoid* $\Pi_1(X)$ is a category whose objects are the points of $X$ and whose morphisms are endpoint-preserving homotopy classes of paths. This is a natural generalization of the [[Fundamental Group of a Topological Space|fundemental group of topological space]]. 

**Def:** A *subcategory of $\mathsf C$* is a category $\sf D$ whose objects are objects of $\sf C$ and whose morphism are just some of those in $\sf C$, with the composition law and identities inherited from $\sf C$. A *full subcategory* is one in which $\text{Hom}_{\sf D}(A, B) = \text{Hom}_{\sf C}(A, B)$ are objects in $\sf C$. 

**Lemma:** Any category $\sf C$ contains a *maximal groupoid*, the subcategory containing all of the objects and only those morphisms that are isomorphisms. 

**Examples:** For any category $\sf C$ and any object $c\in \sf C$.
- There is a category $c/\sf C$ whose objects are morphisms $f:c\to x$ with domain $c$ and in which a morphism from $f:c\to x$ to $g:c\to y$ is a map $h:x\to y$ between the codomains so that the triangle
```tikz
	\usepackage{tikz-cd}
	\usepackage{amsfonts, amsmath, amssymb}
	
	\begin{document}
	\begin{tikzcd}[row sep=1cm, column sep=1cm]
	     &c\arrow[dl, "f"']\arrow[dr, "g"]\\
	     x\arrow[rr, "h"] && y
	   \end{tikzcd}
	\end{document}
```
*commutes*. 
- There is a category ${\sf C}/c$ whose objects are morphisms $f: x\to c$ with codomain $c$ and in which a morphism from $f:x \to c$ to $g:y \to c$ is a map $h: x\to y$ between the domains so that the triangle 
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=1cm, column sep=1cm]
	 x\arrow[rr, "h"]\arrow[dr, "f"'] && y\arrow[dl, "g"] \\
	 &c
   \end{tikzcd}
\end{document}
```
*commutes*.
The categories $c/\sf C$ and ${\sf C}/c$ are called *slice categories* of $\sf C$ *under* and *over* $c$, respectively. We also call $\mathsf C/c$ the *slice category* and $c/\sf C$ the *coslice category*. 

# Functors (to be moved)

**Def:** A *covariant functor* $\mathcal F$ from one category to another category $\mathsf D$ is a map $\mathcal {F}:\mathsf C \to \mathsf D$ that assigns: ^66a925
- To each $A \in \text{ob}(\mathsf C)$, an object $\mathcal F(A) \in \text{ob}(\mathsf D)$
- To each morphism $f: A \to B$ in $\mathsf C$ and a morphism $\mathcal F(f): \mathcal F(A) \to \mathcal F(B)$ in $\mathsf D$
This assignment must satisfy the following conditions:
- *Preservation of Composition*: For any pair of composable morphisms $f: A\to B$ and $g:B \to C$ in $\mathsf C$, we have $$F(g\circ f) = F(g) \circ F(f) $$
- *Preservation of identity morphisms:* For every object $A\in\mathsf C$, we have $$F(\text{id}_A) = \text{id}_{F(A)}$$
An example of a functor is from the category of pointed manifolds to the category of real vector spaces, is the tangent space construction. To each pointed manifold $(N, p)$ it transforms into $T_p N$, for each smooth map $f: (N, p) \to (M, f(p))$ we associate the differential map $df_p: T_p N \to T_{f(p)} M$. 

**Prop:** Let $\mathcal {F}:\sf C \to D$ be a functor from a category $\mathsf C$ to a category $\mathsf D$ If $f:A \to B$ is an isomorphism in $\mathsf C$, then $\mathcal F(f): \mathcal F(A) \to \mathcal F(B)$ is an isomorphism in $\mathsf D$. 

**Example:** The *[[Fundamental Group of a Topological Space|fundamental group]] functor* $\pi_1: \mathsf{Top_*} \to \mathsf{Grp}$ assigns to each pointed topological space $(X, p)$ its fundamental group based at $p$, and to each pointed continuous map its induced homomorphism; and $\pi_1$ is a covariant functor.

**Def:** A *contravariant functor* $\mathcal F$ from the category $\mathsf C$ to another category $\mathsf D$ is a map $\mathcal {F: C \to D}$ that assigns:
- To each $A \in \text{obj}(\mathsf C)$ , an object $\mathcal F(A) \in \text{obj}(\mathsf D)$
- To each morphism $f: A \to B$ in $\mathsf C$ and a morphism $\mathcal F(f): \mathcal F(A) \to \mathcal F(B)$ in $\mathsf D$
This assignment must satisfy the following conditions:
- *Preservation of Composition*: For any pair of composable morphisms $f: A\to B$ and $g:B \to C$ in $\mathsf C$, we have $$F(g\circ f) = F(f) \circ F(g) $$
- *Preservation of identity morphisms:* For every object $A\in\mathsf C$, we have $$\mathcal F(\text{id}_A) = \text{id}_{\mathcal F(A)}$$
