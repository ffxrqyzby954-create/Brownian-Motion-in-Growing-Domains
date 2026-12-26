# Recurrence of reflected Brownian motion in growing convex domains

**Zhouding Liu** · Research preprint · 7 pages

[Read the paper](Growing_Domains.pdf) · [LaTeX source](Growing_Domains.tex) · [Dembo, Huang and Sidoravicius, Theorem 1.15 and Remark 1.16](https://arxiv.org/pdf/1312.4610#page=5)

## How much of a growing region matters for returns?

Let $D_t$ be a deterministic increasing family of convex domains containing a fixed neighborhood of zero, right continuous in the local distance-function topology. It can have jumps, unbounded regions and arbitrarily large aspect ratios. For Brownian motion with normal reflection, Theorem 1.1 gives

$$
\text{almost sure recurrence}\quad\Longleftrightarrow\quad
\int_1^\infty\frac{dt}{|D_t\cap B(0,\sqrt t)|}=\infty .
$$

Up to multiplicative constants and an additive one, the truncated integral gives the expected occupation of a fixed interior ball near zero. Enlarging one growing convex domain to another preserves transience.

For a box in three dimensions with two widths growing linearly and a third of order $(\log t)^b$, $b>0$, the transition is at $b=1$. Recurrence includes the endpoint.

## Relation to earlier work

- [Dembo, Huang and Sidoravicius](https://arxiv.org/abs/1312.4610) proved the transient direction under an inner ball condition. Their recurrent direction used dilations of a fixed smooth shape and further restrictions on growth.
- Theorem 1.2 gives a zero-one law and a sufficient volume condition for smooth, possibly nonconvex growth, including the matching criterion between comparable balls in dimensions at least three. The full intersection-volume test above uses convexity.
- Section 2 adapts a current identity from [Li and Park](https://arxiv.org/abs/2609.28848v2) and [the companion graph paper](https://github.com/ffxrqyzby954-create/Random-Walks-on-Growing-Graphs). Section 3 controls the heat flux before each volume doubling by entropy dissipation.
- Corollary 5.1 gives almost sure ratios of occupation integrals in a recurrent exhaustion of Euclidean space.

This is an AI-assisted, unrefereed proof. Independent checks of the entropy estimate and passage to moving boundaries are welcome.

Build with `latexmk -pdf Growing_Domains.tex` using TeX Live.

**Keywords** — reflected Brownian motion, growing domains, convex bodies, recurrence, transience, moving boundaries, Neumann heat equation, volume growth, occupation times.
