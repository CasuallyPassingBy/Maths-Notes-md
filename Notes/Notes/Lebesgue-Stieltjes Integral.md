---
tags:
  - MeasureTheory
aliases:
  - Lebesgue-Stieltjes Measure
---
Subjects: [[Measure Theory]]
Links: [[Lebesgue Measure]], [[Measurable Functions]], [[Measure Spaces and Measurable Spaces]], [[Functions of Bounded Variation on R]], [[Riemann-Steiltjes Integral on R]]

**Def:** Let $g: [a, b]\to\Bbb R$ is of bounded variation in $[a,b]$ and right-continuous. We define $w((s, t]) := g(t) - g(s)$ and $w(\set{a}) = 0$. Alternatively, the construction works for $g$ left-continuous, $w([s, t))$ and $w(\set b)$. 

By Carathéodory's extenesion theorem, there is uniqye Borel measure $\mu_g$ on $[a,b]$ which agrees with $w$ on every interval $I$. The measure $\mu_g$ arises from an outer measure given by $$\mu_g(E) = \inf \left\{\left.\sum_i \mu_g(I_i) \; \right\rvert\; E\subseteq \bigcup_{i}I_i \right\} $$the infimum taken all over coverings of $E$ by countably many semiopen intervals. This measure is called the *Lebesgue-Stieltjes measure* associated with $g$.

The Lebesgue-Stieltjes integral $$\int_a^b f(x)\, dg(x) := \int f\, d\mu_g.$$This gives us a generalization to the Riemann-Stieltjes integral on $\Bbb R$, just as as using the Lebesgue measure generalizes the Riemann integral. 