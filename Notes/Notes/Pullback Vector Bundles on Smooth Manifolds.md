---
tags:
  - DifferentialGeometry
---
Subjects: [[Differential Geometry]]
Links: [[Vector Bundles on Smooth Manifolds]], [[Bundle Homomorphisms for Vector Bundles]]

**Def:** Let $\pi: E\to N$ be a smooth vector bundle over a smooth manifold $N$, and let $f: M\to N$ be a smooth map from another manifold $M$. The *pullback bundle* $f^*E\to M$ is the bundle over $M$ obtained by attaching to each point $p\in M$ the fiber $E_{f(p)}$ of $E$ over $f(p)$. Define $$f^* E := \{(p,e)\in M\times E\mid f(p)=\pi(e)\}.$$
This is a submanifold of $M\times E$, in particular, it is the fiber product $M\times_N E$. The projection map $$\pi': f^*E \to M, \qquad  \pi'(p, e) = p,$$and the fiber over $p$ is $$(f^*E)_p = \{p\}\times E_{f(p)}\cong E_{f(p)}. $$There's also a natural bundle map covering $f$:$$\tilde f: f^*E\to E, \qquad \tilde f(p, e) = e, $$which restricts to a linear isomorphism on each fiber, since $\{p\}\times E_{f(p)}\cong E_{f(p)}$, $\tilde f$ is the identity on the second factor, and the square
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
     f^*E\arrow[r, "\tilde f"]\arrow[d, "\pi'"] &  E\arrow[d,"\pi"] \\
     M\arrow[r,"f"'] & N
   \end{tikzcd}
\end{document}
```
commutes. 

**Lemma:** Let us note that $f^*E \subseteq M\times E$, and thus inherits the subspace topology, and the smooth structure. 

**Prop:** If $\{U_\alpha, \varphi_\alpha\}$ is a trivializing cover of $E$ with transition functions $\tau_{\alpha\beta}: U_\alpha\cap U_\beta\to \text{GL}(k, \Bbb R),$ then $\{f^{-1}[U_\alpha]\}$ trivialises $f^*E$, and the transition functions of $f^*E$ are simply $$(f^*\tau_{\alpha\beta}) = \tau_{\alpha\beta}\circ f. $$
**Th:** If $M$ and $N$ are smooth manifolds with or without boundary, $\pi: E\to N$ is a smooth vector bundle over $N$, and $f: M\to N$ is a smooth function, then $f^*E$ is is a smooth vector bundle over $M$ of the same rank as $E$. 

**Universal Property:** For any vector bundle $\pi_F:F\to M$ and any smooth bundle homomorphism $\varphi: F\to E$ covering $f$, meaning that $$\pi \circ \varphi = f\circ\pi_F, \qquad \varphi|_{F_p}: F_p \to E_{f(p)} \text{ linear for each }p\in M, $$there exists a unique bundle hommorphism $\hat\varphi:F \to f^*E$ covering $\text{id}_M$ such that $$\tilde f \circ \hat\varphi = \varphi. $$Diagramatically, we can write it as
```tikz
\usepackage{tikz-cd}
\usepackage{amsfonts, amsmath, amssymb}

\begin{document}
\begin{tikzcd}[row sep=2cm, column sep=2cm]
	F \arrow[ddr, bend right, "\pi_F"']\arrow[drr, bend left, "\varphi"] \arrow[dr, "\hat\varphi"]\\
	& f^*E\arrow[r, "\tilde f"]\arrow[d, "\pi'"] &  E\arrow[d,"\pi"] \\
	& M\arrow[r,"f"'] & N
   \end{tikzcd}
\end{document}
```

**Cor:** Let $M, N$ and $P$ be smooth manifold, and $E\to P$ be a smooth vector bundle over $P$. If $f: M\to N$ and $g: N\to P$ are smooth functions, then $(g\circ f)^*E\cong f^*(g^* E)$ as smooth vector bundles.

**Prop:** Let $M$ and $N$ be smooth manifolds with or without boundary, let $E\to N$ be a smooth vector bundle over $N$, and $f:M\to N$ be a smooth function. We can define the pullback of sections via the $\Bbb R$-linear map $$f^*: \Gamma(E) \to \Gamma(f^*E), \qquad (f^*s)(p) = (p, s(f(p))). $$
**Example:** Let $M$ be a smooth manifold with or without boundary. Given a smooth curve $\gamma:I \to M$, we see that a vector field along $\gamma$, is just a continuous section of $\gamma^*TM$, and a smooth vector field along $\gamma$ is just a smooth section of $\gamma^*TM$. Let us consider one example of this sections $\gamma' \in \Gamma(\gamma^*TM)$, defined by $$\dot\gamma(t) := (t,\gamma'(t)), $$the $\dot\gamma$ is the vector field along $\gamma$ obtained from $d\gamma:TI \to \gamma^*TM$. 