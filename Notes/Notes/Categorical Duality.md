---
tags:
  - CategoryTheory
---
Subjects: [[Category Theory]]
Links: [[Abstract and Concrete Categories]]

**Def:** Let $\sf C$ be any category. The *opposite category* ${\sf C}^\text{op}$ has 
- the same objects as in $\sf C$, and
- a morphism $f^\text{op}$ in $\sf C^\text{op}$ for each morphism $f$ in $\sf C$ so that the domain of $f^\text{op}$ defined to be the codomain of $f$ and the codomain of $f^\text{op}$ is defined to tbe the domain of $f$: i.e., $$f^\text{op}: X\to Y \in \text{mor}({\sf C}^\text{op})\iff f: Y\to X\in \text{mor}({\sf C}). $$
- For each object $X$, the arrow $\text{id}_X^\text{op}$ serves as its identity in $\sf C^\text{op}$.
- To define composition, observe that a poar of morphisms $f^\text{op}, g^\text{op}$ in $\sf C^\text{op}$ is composable precisely when the pair $g, f$ is composable in $\sf C$, namely, precisely when the codomain of $g$ equals the domain of $f$. We then define $g^\text{op}\circ f^\text{op}$ to be $(f\circ g)^\text{op}$. 

**Obs:** If $f$ is an isomorphism in category $\sf C$, then $f^\text{op}$ is an isomorphism in category $\sf C^\text{op}$. 

**Prop:** We see that $\mathsf C/c \cong (c/\mathsf C^\text{op})^\text{op}$. 

**Examples:** 
- If $G$ is a gorup, regarded as a one-object groupoid, the category $(\mathsf B G)^\text{op} \cong \mathsf B(G^\text{op})$ is again a one-object groupoid, and hence a group. The group $G^\text{op}$ is called the *opposite group* and is used to define right actions as a special case of left actions.

**Lemma:** The following statements are equivalent.
- $f: x\to y$ is an isomorphism in $\sf C$.
- For all objects $c\in \sf C$, post-composition with $f$ defines a bijection $f_*: \mathsf C(c, x) \to \mathsf C(c, y)$. 
- For all objects $c\in \sf C$, pre-composition with $f$ defines a bijection $f^*:\mathsf C(y, c)\to \mathsf C(x, c)$. 

**Def:** A morphism $f: x\to y$ in a category is
- a *monomorphism* if for any parallel morphisms $g,h : w\rightrightarrows x$, $f\circ g = f\circ h$ implies that ${g = h;}$ or
- an *epimorphism* if for any parallel morphisms $g, h: y \rightrightarrows z$, $g\circ f = h\circ f$ implies that $g = h$.

**Note:** A monomorphism or epimorphism in $\sf C$ is, respectively, an epimorphism or monomorphism in $\sf C^\text{op}$. In adjectival form, a monomorphism is *monic* and an epimorphism is *epic*. In common shorthad, a monomorphism is a *mono* and en epimorphism is an *epi*. For graphical emphasis, monos are often decorated with a tail "$\rightarrowtail$" or "$\hookrightarrow$" while epis may be decorated at their head "$\twoheadrightarrow$". 

**Obs:** The following dual statements re-express the definition of monos and epis.
- $f:x\to y$ is a monomorphism in $\sf C$ iff for all objects $c\in \sf C$, post-composition with $f$ defines an injection $f_*: \mathsf C(c, x)\to \mathsf C(c, y)$.
- $f: x\to y$ is an epimorphism in $\mathsf C$ iff for all objects $c\in\mathsf C$, pre-composition with $f$ defines an injection $f^*: \mathsf C(y, c)\to \mathsf C(x, c)$.

**Example:** Suppose $f: X\to Y$ is a monomorphism in the category of sets, Then, in particular, given any two maps $x, x': 1\rightrightarrows X$, whose domain is the singleton set, if $f\circ x = f\circ x'$ then ${x = x'}$. Thus, monomorphism are injective functions. Conversely, any injective function can easily be seen to be a monomorphism. Similarly, a function $f: X\to Y$ is an epimorphism in the category of sets if it is surjective. 

**Def:** Suppose $x\stackrel{s}{\to}y\stackrel{r}{\to}x$ are morphism so that $r\circ s = \text{id}_x$. The map $s$ is a *section* or *right inverse* to $r$, while the map $r$ defines a *rectraction* or *left inverse* to $s$. The maps $s$ and $r$ express the object $x$ as a *retract* to the object $y$. 

In this case, $s$ is always a monomorphism, and, dually, $r$ is always an epimorphism. To acknowledge the presence of these one-sided inverses, $s$ is said to be a *split monomorphism* and $r$ is said to be a *split epimorphism*.

**Prop:**
- A morphism $f: x\to y$ is a split epimorphism in a cateogory $\sf C$ iff for all $c\in \sf C$, post-composition $f_*:\mathsf C(c, x) \to \mathsf C(c, y)$ defines a surjective function. 
- By duality, $f$ is a split monomorphism iff for all $c\in \sf C$, pre-composition, ${f^*: \mathsf C(y, c)\to \mathsf C(x, c)}$ is a surjective function. 

**Obs:** We see that an isomorphism is both monic and epic, but the converse is need not hold in general. For example, the inclusion $\Bbb Z\hookrightarrow \Bbb Q$ is both monic and epic in the category $\sf Ring$, but this map is not an isomorphism: there are no ring homomorphisms from $\Bbb Q$ to $\Bbb Z$.

**Lemma:**
- If $f: x\rightarrowtail y$ and $g: y\rightarrowtail z$ are monomorphisms, then so is $g\circ f: x\rightarrowtail z$.
- If $f:x\to y$ and $g: y\to z$ are morphism so that $g\circ f$ is monic, then $f$ is monic.
Dually:
- If $f: x\twoheadrightarrow y$ and $g: y\twoheadrightarrow z$ are epimorphisms, then so is $g\circ f: x\twoheadrightarrow z$.
- If $f:x\to y$ and $g: y\to z$ are morphism so that $g\circ f$ is epic, then $g$ is epic.

**Prop:** A morphism that is both a monomorphism and a split epimorphism is necessarily an isomorphism. By duality, a split monomorphism that is an epimorphism is also an isomorphism.