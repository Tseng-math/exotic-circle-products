# Exotic smooth structures on products of three-manifolds with the circle

**Tseng**

[Paper (PDF)](circle-products.pdf) · [LaTeX source](circle-products.tex)

## Main results

**Theorem A.** For every closed connected oriented three-manifold $N$, the manifolds

```math
(N \times S^1) \mathbin{\#} nE, \qquad n \geq 0,
```

are homeomorphic to $N \times S^1$ and pairwise nondiffeomorphic even after forgetting orientation. The same homotopy four-sphere $E$ works for every $N$.

**Theorem B** gives a uniform bound on connected-sum relations by comparing two cuts of an infinite cyclic cover. Theorem A combines this bound with Tang’s additive invariant, constructed from OpenAI’s polynomial monopole degree and nonvanishing theorems.

**Corollary 1.1.** Let

```math
Y_n = \mathbb{T}^4 \mathbin{\#} nE.
```

A smooth $d$-sheeted covering $Y_n \to Y_m$ exists precisely when $n = dm$.

## Building the paper

The LaTeX source includes the diagram and bibliography. Compile twice with pdfLaTeX.

```sh
pdflatex -halt-on-error circle-products.tex
pdflatex -halt-on-error circle-products.tex
```

## AI disclosure

The author selected the problem. AI developed the proof and wrote the manuscript.
