---
tags:
  - CategoryTheory
---
Subjects: [[Category Theory]]
Links: [[Functoriality]], [[Abstract and Concrete Categories]]

**Def:** Given categories $\sf C$ and $\sf D$ and functors $F, G: \sf C\rightrightarrows D$, a *natural transformation* $\alpha: F \Rightarrow G$ consists of: an arrow $\alpha_c: F(c) \to G(c)$ in $\sf D$ for each object $c\in \sf C$, the collection of which define the *components* of the natural transformation, so that, for any morphism $f: c\to c'$ in $\sf C,$ the following square of morphisms in $\sf D$
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     F(c)\arrow[r, "\alpha_c"]\arrow[d, "F(f)"'] & G(c)\arrow[d, "G(f)"]  \\
     F(c')\arrow[r, "\alpha_{c'}"'] & G(c')
\end{tikzcd}
\end{document}
```
*commutes*, i.e., has common composite $F(c) \to G(c')$ in $\sf D$.

A *natuaral isomorphism* is a natural transformation $\alpha: F\Rightarrow G$ in which every component $\alpha_c$ is an isomorphism. In this case, the natural isomorphism may be depicted as $\alpha: F\cong G$.

The boundary data needed to define a natural transformation $\alpha$ is often displaued in a globular diagram:
```tikz
\usepackage{tikz-cd}
\begin{document}
\begin{tikzcd}[column sep=large]
\mathsf{C}
  \arrow[r, bend left=50, "F", ""{name=F, below}]
  \arrow[r, bend right=50, "G"', ""{name=G, above}]
  & \mathsf{D}
  \arrow[Rightarrow, from=F, to=G, "\alpha"']
\end{tikzcd}
\end{document}
```

**Example:**
- For a vector space of any dimension the map $\text{ev}: V \to V^{**}$ that sends $v\in V$ to the linear function $\text{ev}_v: V^*\to K$ defines the componetns of a natural transfomration from the identity endofunctor of ${\sf Vect}_K$ to the double dual functor. To check that the naturality square 
	```tikz
		\usepackage{tikz-cd}
		\usepackage{amsfonts, amsmath, amssymb}
		
		\begin{document}
		\begin{tikzcd}[row sep=2cm, column sep=2cm]
		    V\arrow[r, "\text{ev}"]\arrow[d, "\phi"'] & V^{**}\arrow[d, "\phi^{**}"]  \\
		     W\arrow[r, "\text{ev}"] & W^{**}
		\end{tikzcd}
		\end{document}
	```
	commutes for any linear map $\phi: V\to W$, it suffices to consider the image of a generci vector $v\in V$. 
- There is a natural transformation $\eta: 1_\mathsf{Set} \Rightarrow P$ from the identity to the covariant powerset functor whose components $\eta_A: A\to \mathcal P(A)$ are the functions that carry $a\in A$ to the singleton $\set{a}\in \mathcal P(A)$. 
- For $G$ a group, We see that a functor $X: \mathsf BG\to \sf C$ correspinds to an object $X\in \sf C$ equipped with a left action of $G$. We now see that a natural transformatiion between a pair of functors $X, Y: \mathsf BG\rightrightarrows \sf C$ must consist of a single morphism $\alpha: X\to Y$ in $\sf C$ that is $G$-equivaint, meanint that for each $g\in G$, the diagram 
	```tikz
		\usepackage{tikz-cd}
		\usepackage{amsfonts, amsmath, amssymb}
		
		\begin{document}
		\begin{tikzcd}[row sep=2cm, column sep=2cm]
		    X\arrow[r, "\alpha"]\arrow[d, "g_*"'] & Y\arrow[d, "g_*"]  \\
		     X\arrow[r, "\alpha"] & Y
		\end{tikzcd}
		\end{document}
	```
	commutes.
- The open and closed subset functors are naturally isomorphic when they are regarded as functors $\mathcal{O, C}: \sf Top^\text{op}\to Set$ valued in the category of sets. The components $\mathcal O(X) \cong \mathcal C(X)$ of the natural isomorphisms by taking an open set of $X$ to its complement. 

**Prop:** We see that a natural transformation between a parallel pair of functors between groups, regarded as one-object categories is 