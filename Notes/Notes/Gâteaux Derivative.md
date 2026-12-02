---
tags:
  - NonlinearFunctionalAnalysis
---
Subjects: [[Nonlinear Functional Analysis]]
Links: [[Fréchet-Derivative]], [[Differentiability of Vector valued functions of Rn#^5fd4a0|Partial Derivatives in Rn]] 

We have the the limit called the directional derivative of $\varphi$ at $u_0$ in the direction $v$. We get the function ${\cal G}\varphi(u_0):V \to W$, given as
$$
{\cal G}\varphi(u_0)v :=\lim_{t\to 0}\frac{\varphi(u_0+tv)-\varphi(u_0)}{t}
$$

**Def:** The function $\varphi:\Omega\to W$ is Gâteaux differentiable at the point $u_0\in \Omega$ if for all $v\in V$, there's a directional derivative of $\varphi$ at $u_0$ in the direction $v$ and the function ${\cal G}\varphi(u_0)$ defined above belongs to ${\cal B}(V, W)$. 

$\varphi$ is *Gâteaux-differentiable on $\Omega$* if it is differentiable at every point $u\in \Omega$. The function
$$
{\cal G}\varphi:\Omega\to {\cal B}(V, W)
$$
is called the *Gâteaux derivative* of $\varphi$. 

**Th:** $\varphi:\Omega \to W$ is of class $\cal C^1$ on $\Omega$ iff $\varphi$ is Gâteaux-differentiable on $\Omega$ and its Gâteaux derivative ${\cal G}\varphi:\Omega\to {\cal B}(V, W)$ is continuous. In this case $\varphi'={\cal G}\varphi$.

**Prop:** Let $f: \Bbb R\to \Bbb R$ a $\mathcal C^1$ function. The function $\varphi: \mathcal C[a,b]\to \Bbb R$ given by $$\varphi(u) :=\int_a^b f(u(t))\, dt $$is a $\mathcal C^1$ function on $\mathcal C[a, b]$ and its derivative is $$\varphi'(u) v = \int_a^b f'(u(t))v(t)\, dt.  $$
