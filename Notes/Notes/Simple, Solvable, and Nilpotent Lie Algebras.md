---
tags:
  - ModuleTheory
---
Subjects: [[Module Theory]]
Links: [[Derivations]], [[Modules and Algebras]], [[Lie Algebras]], [[Simple Groups]], [[Nilpotent Groups]], [[Solvable Groups]]

**Def:** A Lie algebra $\frak g$ is called *irreducible* if the only ideas in $\frak g$ are $\frak g$ and $\{0\}$. A Lie algebra is called *simple* if it is irreducible and $\dim {\frak g} \ge 2$.

We can give an equivalent definition of a simple Lie algebra to be irreducible and noncommutative.

**Prop:** The Lie algebra $\mathfrak{sl}(2,\Bbb C)$ is simple. 

**Def:** If $\frak g$ is a Lie algebra, then the *commutator ideal* in $\frak g$, denoted by $[\mathfrak{g, g}]$ is the space of linear combinations of commutators, that is, the space of elements $Z$ in $\frak g$ that can be expressed as $$Z = \sum_{i = 1}^n c_i[X_i, Y_i] $$for some constants $c_i$ and vectors $X_i, Y_i\in \frak g$.

**Def:** For any Lie algebra $\frak g$, we define a sequence of subalgebras $\mathfrak g_0, \mathfrak g_1, \mathfrak g_2, \dots$ of $\mathfrak g$ inductively as follows $$\begin{align*} \mathfrak g_0&:= \mathfrak g, \\ \mathfrak g_{n+1} &:= [\mathfrak g_n, \mathfrak g_n].\end{align*}$$These subalgebras are called the *derived series* of $\mathfrak g$. A Lie algebra of $\mathfrak g$ is called *solvable* if $\mathfrak g_n = \{0\}$ for some $n <\omega$. 

Which is completely analogous for the definition of a [[Solvable Groups|solvable group]].

**Def:** For any Lie algebra $\mathfrak g$, we define a sequence of ideals $\mathfrak g^n$ in $\mathfrak g$ inductively as follows. $$\begin{align*} \mathfrak g^0 &:= \mathfrak g,\\ \mathfrak g^{n+1} &:= [\mathfrak g, \mathfrak g^n].\end{align*}$$These algebras are called the *upper central series* of $\mathfrak g$. A Lie algebra $\mathfrak g$ is said to be *nilpotent* if $\mathfrak g^n = \{0\}$ for some $n<\omega$. 

A complete analogue of [[nilpotent groups]].

**Prop:** If $\mathfrak g\subseteq \mathfrak{ gl}(3, \Bbb R)$ denotes the space of $3\times 3$ upper triangular with zeros on the diagonal, The Lie algebra $\mathfrak g$ is a nilpotent Lie algebra.

**Prop:** If $\mathfrak g\subseteq \mathfrak{gl}(2,\Bbb C)$, denotes the space of $2\times 2$ matrices of the form $$\begin{pmatrix}a&b\\ 0& c\end{pmatrix} $$with $a, b$ and $c$ in $\Bbb C$, then $\mathfrak g$ is a solvable but not nilpotent Lie algebra. 