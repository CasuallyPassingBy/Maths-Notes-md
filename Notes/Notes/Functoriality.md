---
tags:
  - CategoryTheory
---
Subjects: [[Category Theory]]
Links: [[Abstract and Concrete Categories]], [[Categorical Duality]]

**Def:** A *functor* $F: \sf C\to D$, between categories $\sf C$ and $\sf D$, consists of the following data:
- An object $F(c)\in \sf D$, for each object $c\in\sf C$.
- A morphism $F(f):F(c) \to F(c')\in \sf D$, for each morphism $f:c\to c'\in \sf C$, so that the domain and codomain of $F(f)$ are, respectively, equal to $F$ applied to the domain or codomain of $f$.
The assignment are required to satisfy the following two *functoriality axioms*:
- For each composable pair $f, g$ in $\sf C$, $F(g) \circ F(f) = F(g\circ f)$.
- For each object $c$ in $\sf C$, $F(\text{id}_c) = \text{id}_{F(c)}$ 
An *endofunctor* is a functor whose domain is equal to its codomain.

**Examples:** 
- There is an endofunctor $P: \sf Set\to Set$ that sends a set $A$ to its power set $\mathcal P(A)$ and a function $f: A\to B$ to the direct-image function $f_*: \mathcal P(A) \to \mathcal P(B)$ that sends $A'$ to $f[A']$. 
- We call a functor *forgetful* for any functor that forgets structure. Examples:
	- $U: \sf Group\to Set$ sends a group to its underlying set and group homomorphism to its underlying function.
	- $U: \sf Top\to Set$ sends a topological space to its underlying set.
	- There are two natural forgetful functors $V, E: \sf Graph \rightrightarrows Set$ that send a graph to its vertex or edge sets, respectively.
	- $\mathsf{Mod}_R \to \sf Ab$ and $\sf Ring \to Ab$ are intermediate forgetful functors because they forget some but not all of the algebraic structure. 
	- There are forgetful functors $\sf Group \to Set_*$ and $\sf Ring\to Set_*$ that take the basepoint to be the identity and zero elements, respectively.
	- There are functors $\sf Top \to Htpy$ and $\sf Top\to Htpy_*$ that act as the identity on objects and send a (based) continuous function to its homotopy class. 
- The *fundamental group* defines a functor $\pi_1: \sf Top_* \to Group$; a continuous function ${f:(X, x) \to (Y, y)}$ of based spaces induces a group homomorphism ${f_*:\pi_1(X, x)\to \pi_1(Y, y)}$ and this assignment is functorial. A precise expression of the statement that "the fundamental group is a homotopy invariant" is that this functor factors through the functor $\sf Top_* \to Htpy_*$ to define a functor $\pi_1:\sf Htpy_* \to Group$. 
- A related functor $\Pi_1: \sf Top \to Groupoid$ assigns an unbased topological space its fundamental groupoid. A continuous function $f: X\to Y$ induces a functor ${f_* : \Pi_1(X) \to \Pi_1(Y)}$ that carries a point $x\in X$ to the point $f(x)\in Y$. This mapping extends to morphisms in $\Pi_1(X)$ because functions preserve paths and path homotopy classes.
- For each $n \in \Bbb Z$, there are functors $Z_n, B_n, H_n: {\sf Ch}_R \to {\sf Mod}_R$. The functor $Z_n$ computes the $n$-cycles defined by $Z_n C_\bullet := \ker(d: C_{n}\to C_{n-1})$. The functor $B_n$ computes the $n$-boundary defined by $B_n C_\bullet:= \text{im}(d: C_{n+1}\to C_n)$. The functor $H_n$ computes the $n$th homology $H_n C_\bullet := Z_nC_\bullet/B_nC_\bullet.$  We see that these constructions are functorial. Considering all degrees simultaneously, the cycle, boundary, and homology functors assemble into functors $Z_*, B_*, H_*: {\sf Ch}_R \to {\sf GrMod}_R$ from the category of chain complex ot the category of graded $R$-modules. The [[Singular Homology]] of a topological space is defined by a precomposing $H_*$ with a suitable functor ${\sf Top \to Ch}_R$. 
- If we regard groups as one-object groupoids, then the categorical analogue of group homomorphisms is a functor between the one-object groupoids.
- If we regard preorders as categories, then the categorical analogue order-preserving functions are functors between these preorder categories. 

**Th (Brouwer Fixed Point Theorem):** Any continuous endomorphism of a $n$-dimensional ball has a fixed point. 

This is possible becuase of the $n$th singular homology functor $H_n: \sf Top_* \to Group$. 

**Def:** Given functors $F: \sf D\to C$ and $G: \sf E\to C$, then there is a category, called the *comma category* $F\downarrow G$, which has 
- as objects, triples $(d\in {\sf D}, e\in {\sf E}, f: F(d) \to G(e) \in {\sf C})$, and
- as morphism $(d, e, f)\to (d', e', f')$, a pair of morphisms $(h: d\to d', k: e\to e')$ so that the square
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     F(d)\arrow[r, "f"]\arrow[d, "F(h)"'] & G(e)\arrow[d, "G(k)"'] \\
     F(d')\arrow[r, "{f'}"] & G(e')
   \end{tikzcd}
\end{document}
```
commutes in $\sf C$, i.e., so that $f'\circ F(h) = G(k) \circ f$.

**Prop:** We can define a projection functor $\text{dom}: \sf F \downarrow G \to D$ to be defined via:
- $\text{dom}((d, e, f)) = d$, and
- $\text{dom}((h, k)) = h$.
Similarly, we define a projection functor to the codomain $\text{cod}: \sf F\downarrow G \to E$ to ve defined via
- $\text{cod}((d, e, f)) = e$, and
- $\text{cod}((h, k)) = k$.

**Prop:** Let $\sf C$ be a category and $c$ be an object in that category. If $\mathbf 1$ is the terminal category, then the functor $\Delta_c: \mathbf 1\to \sf C$ that sends $*$ to $c$ leads to $\mathsf C/c\cong \text{id}_\mathsf C\downarrow \Delta_c$ and $c/\mathsf C \cong \Delta_c \downarrow \text{id}_\mathsf C$. 

**Def:** A *contravariant functor* $F$ from $\sf C$ to $\sf D$ is a functor $F: \sf C^\text{op}\to D$. Explicitly, this consists of the following data:
- An object $F(c)\in \sf D$, for each object $c\in\sf C$.
- A morphism $F(f):F(c') \to F(c)\in \sf D$, for each morphism $f:c\to c'\in \sf C$, so that the domain and codomain of $F(f)$ are, respectively, equal to $F$ applied to the codomain or domain of $f$. 
The assignment are required to satisfy the following two *functoriality axioms*:
- For each composable pair $f, g$ in $\sf C$, $F(f) \circ F(g) = F(g\circ f)$.
- For each object $c$ in $\sf C$, $F(\text{id}_c) = \text{id}_{F(c)}$ 

**Notation:** To avoid unnatural arrow-theoretic representations, a morphis in the domain of a functor $F: \sf C^\text{op}\to D$ will always be depicted as an arrow $f:c\to c'$ in $\sf C$, pointing from its domain in $\sf C$ to its codomain in $\sf C$. Similarly, its image will always be depicted as the arrow ${F(f): F(c') \to F(c)}$ in $\sf D$, pointing from its domain to its codomain. 

**Examples:** 
- The contravariant power set functor $P: \sf Set^\text{op}\to Set$ sends a set $X$ to its power set $\mathcal P(X)$ and a function $f:X \to Y$ to the inverse function $f^{-1}: \mathcal P(Y) \to \mathcal P(X)$ that sends $B\subseteq Y$ to $f^{-1}[B]$. 
- There is a functor $(-)^*: {\sf Vect}_K^\text{op} \to {\sf Vect}_K$ that carries a vector space to its *dual vector space* $V^* := \text{Hom}(V, K)$. A vector in $V^*$ is a linear functional on $V$. This functor is contravariant, with a linear map $\phi: V\to W$ sent to the linear map $\phi^*: W^* \to V^*$ that pre-composes a linear functional $W\to K$ with $\phi$.
- The functor $\mathcal O: \sf Top^\text{op}\to Poset$ that carries a space $X$ to its poset $\mathcal O(X)$ of open subsets is contravariant on the category of spaces: a continuous map $f: X\to Y$ gives rise to a function $f^{-1}: \mathcal O(Y) \to \mathcal O(X)$ that carries an open subset $U\subseteq Y$ to its preimage $f^{-1}[U]$, which is open in $X$. A similar functor $\mathcal C: \sf Top^\text{op}\to Poset$ carries a space to its poset of closed subsets.
- There is a contravariant functor $\text{Spec}: \sf CRing^\text{op}\to Top$ that sends a commutative ring $R$ to its set $\text{Spec}(R)$ of rime ideals given the [[Zariski Topology]]. For any ring homomorphism ${\phi: R\to S}$ and prime ideal $\mathfrak p\subseteq S$, the inverse image $\phi^{-1}[\mathfrak p]\subseteq R$ is a prime ideal of $R$, and the inverse image function $\phi^*: \text{Spec}(S) \to\text{Spec}(R)$ defined via $\phi({\frak p}) := \phi^{-1}[{\frak p}]$ is continuous with respect to the Zariski topology.

**Def:** For a generic small category $\sf C$, a functor $\sf C^\text{op}\to Set$ is called a *set-valued presheaf* on $\sf C$. 

**Examples:**
- A typical example is the functor $\mathcal O(X)^\text{op}\to \sf Set$ whose domain is the poset $\mathcal O(X)$ of open subsets of a topological space $X$ and whose value at $U\subseteq X$ is the set of continuous real-valued functions on $U$. The action on morphisms is by restriction. 
- Let $\Delta$ be the category of finite non-empty ordinals and order preserving maps. Additionally, we call $\Delta$ the *simplex category*. Set-valued presheaves on $\Delta$ are called *simplicial sets*.

**Lemma:** Functors preserve isomorphisms, split monomorphisms, and split epimorphisms.

**Example:** Let $G$ be a group, regarded as a one-object category $\mathsf BG$. A functor $X: \mathsf BG\to \sf C$ specifies an object $X\in \mathsf C$, the unique object in its image, together with an endomorphism ${g_*: X\to X}$ for each $g\in G$. This assignment must satisfy two condition:
- $h_* g_* = (hg)_*$ for all $g, h\in G$.
- $e_* = \text{id}_X$ where $x\in G$ is the identity element.
In summary, the functor $\mathsf BG \to \sf C$ defines an *action* of the group $G$ on the object $X\in \sf C$. When $\sf C= Set$, the object $X$ endowed with such an action is called a $G$-*set*. When ${\sf C = Vect}_K$, the object is called a $G$-*representation*. When $\sf C= Top$, the object $X$ is called a $G$-*space*. 

The action specified by a functor $\mathsf BG \to \sf C$ somtimes called a *left action*. A *right action* is a functor $\mathsf BG^\text{op}\to\sf C$. As before, each $g\in G$ determines an endomorphism $g^*:X \to X$ in $\sf C$ and the identity element must act trivially. But now, for a pair of elements $g,h\in G$ these action must satisfy the composition rule $(hg)^* = g^*h^*$.

**Cor:** When a group $G$ acts functorially on an object $X$ in a category $\sf C$, its elements $g$ must act by automorphism $g_*: X\to X$ and, moreover $(g_*)^{-1} = (g^{-1})_*$. 

**Def:** If $\sf C$ is locally small, then for any object $c\in \sf C$ we may define a pair covariant and contravariant *functors presented by* $c$: 
```tikz
\usepackage{tikz-cd}
\begin{document}
\begin{tikzcd}[column sep=1.4em, row sep=2em]
  \mathsf{C} \arrow[r, "{\mathsf{C}(c,-)}"] & \mathsf{Set} \\
  x \arrow[d, "f"'] \arrow[r, phantom, "\mapsto"] & {\mathsf{C}(c,x)} \arrow[d, "f_*"] \\
  y \arrow[r, phantom, "\mapsto"] & {\mathsf{C}(c,y)}
\end{tikzcd}
\qquad
\begin{tikzcd}[column sep=1.4em, row sep=1.6em]
  \mathsf{C}^{\mathrm{op}} \arrow[r, "{\mathsf{C}(-,c)}"] & \mathsf{Set} \\
  x \arrow[d, "f"'] \arrow[r, phantom, "\mapsto"] & {\mathsf{C}(x,c)} \\
  y \arrow[r, phantom, "\mapsto"] & {\mathsf{C}(y,c)} \arrow[u, "f^*"']
\end{tikzcd}
\end{document}
```
The notation suggests the action on objects: the functor $\mathsf C(c, -)$ carries $x\in \sf C$ to the set $\mathsf C(c, x)$ of arrows from $c$ to $x$ in $\sf C$. Dually, the functor $\mathsf C(-, c)$ carries $x\in \sf C$ to the set $\mathsf C(x, c)$. 

The fucntor $\mathsf C(c, -)$ carries a morphism $f: x\to y$ to the post-composition function ${f_*: \mathsf C(c, x) \to \mathsf C(c, y)}$. Dually, the functor $\mathsf C(-, c)$ carries $f$ to the pre-composition function ${f^*: \mathsf C(y, c) \to \mathsf C(x, c)}$. Note that post-composition defines a *covariant* action on hom-sets, while precomposition defines *contravariant* action.

**Def:** For any categories $\sf C$ and $\sf D$, there is a category $\sf C\times D$, their *product*, whose
- objects are ordered pairs $(c, d)$ where $c$ is an object of $\sf C$ and $d$ is an object of $\sf D$, 
- morphisms are ordered pairs $(f, g): (c, d)\to (c', d')$, where $f: c\to c'\in \text{mor}({\mathsf C})$ and ${g: d\to d'\in \text{mor}(\mathsf D)}$, and
- in which composition and identities are defined componentwise.

**Def:** If $\sf C$ is a locally small, then there is a *two-sided represented functor* $$\sf C(-,-):  C^\text{op}\times C \to Set$$defined in the evident manner. A pair of objects $(x, y)$ is mapped to the hom-set $\mathsf C(x, y)$. A pair of morhism $f: w\to x$ and $g: y\to z$ is sent to the function
```tikz
\usepackage{tikz-cd}
\begin{document}
\begin{tikzcd}[column sep=2.2em, row sep=1.2em]
  {\mathsf{C}(x,y)} \arrow[r, "{(f^*,h_*)}"] & {\mathsf{C}(w,z)} \\
  g \arrow[r, phantom, "\mapsto"] & h\circ g\circ f
\end{tikzcd}
\end{document}
```

**Def:** We define $\sf Cat$ to be the category whose objects are small ccategories and whose morphism are functors between them. 

**Obs:** This category is locally small but not small: it contains $\sf Set, Poset, Monoid, Group$, and $\sf Groupoid$ as proper subcategories. 

**Def:** We define $\sf CAT$ to be the category of locally small categorues; the category $\sf CAT$ defined in this way is not locally small, and so is excluded.

**Note:** The category of categories gives rise to a notion if an *isomorphism of categoris*. An isomorphism of categories is given by a pair of inverse functors $F: \sf C\to D$ and $G \sf: D \to C$ so that the composites $G\circ F$ and $F\circ G$, respectively, equal the identity functors on $\sf C$ and on $\sf D$. An isomorphism induces a bijection between the objects of $\sf C$ and objects of $\sf D$ and likewise for morphisms.

**Examples:**
- The functor $(-)^\text{op}: \sf CAT\to CAT$ defines a non-trivial automorphism of the category of categories. Note that a functior $F: \sf C\to D$ also defines a functor $F: \sf C^\text{op}\to D^\text{op}$.
- For any group $G$, the categories $\mathsf BG$ and $\mathsf BG^\text{op}$ are isomorphic via the functor $(-)^{-1}$ that sends each morphism $g\in G$ to its inverse.
- Similarly, any groupoid is isomorphic to its oppposite category via the functor that acts as the identity on objects and sends a morphism to its uniqye inverse morphism.
- For any topological space $X$, there is a contravariant isomorphism of poset categories ${\mathcal O(X)\cong \mathcal C(X)^\text{op}}$ that associates an open subset of $X$ to its closed complement.
- The category $\mathsf{Mat}_R$ is isomorphic to its opposite via an identity-on-objects functor that carries a matrix to its transpose. 
- Let $E/F$ be a finite *Galois extension* and the size of the group $\text{Aut}(E/F)$ of automorphism of $E$ fixing every element of $F$ is equal to the index $[E: F]$. In this case, $G := \text{Aut}(E/F)$ is the called the *Galois group* of the Galois extension of $E/F$.
  Consider the *orbit category* $\mathcal O_G$ associated to the group $G$. Its objects are subgroups ${H\le G,}$ which we identify with the left $G$-set $G/H$ of left cosets of $H$. Morphisms ${G/H \to G/K}$ are $G$-equivariant maps. We see that morphisms are of the form ${gH\mapsto g\gamma K,}$ where $\gamma\in G$ is an element so that $\gamma^{-1}H \gamma\subseteq K$.
  Let ${\sf Field}^E_F$ denote the subcategory of $F/\sf Field$ whose objects are intermediate fields ${F\subseteq K \subseteq E}$. A morphism $K \to L$ is a field homomorphism that fixes the elements of $F$ pointwise. Note that the group of automorphisms of the object $E$ in ${\sf Field}^E_F$ is the Galois group $\text{Aut}(E/F)$. 
  We define a functor $\Phi: \mathcal O_G^\text{op}\to {\sf Field}^E_F$ that sends $H\le G$ to the subfield of $E$ of elements that are fixed by $H$ under the action of the Galois group. If $G/H\to G/K$ is induced by $\gamma$, then the field homomorphism $x\mapsto \gamma(x)$ sends an elenent $x\in E$ that is fixed by $K$ to an element $\gamma(x)\in E$ that is fixed by $H$. This defines the action of the functor $\Phi$ on morphisms. [[Galois Groups of Polynomials|The fundamental theorem of Galois theory]] asserts that $\Phi$ defines a bijection on objects in fact more is true: $\Phi$ defines an isomorphism of categories $\mathcal O_G^\text{op}\cong {\sf Field}^E_F$. 
