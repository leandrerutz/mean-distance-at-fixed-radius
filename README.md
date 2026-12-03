# Average distance at fixed radius in graphs without induced stars

Leandre Rutz · Manuscript dated 3 December 2026 · Posted to GitHub 3 December 2026

[Read the paper (PDF)](Rutz-Mean-Distance.pdf) · [LaTeX source](Rutz-Mean-Distance.tex)

An AutoGraphForge conjecture put the average distance between vertices in a connected claw-free graph at most $13/9$ times its radius. Two complete graphs on six vertices sharing a single vertex exceed the bound by exactly $1/99$. The paper proves that this 11-vertex example is the unique smallest counterexample, up to relabeling.

## How the count works

The shared vertex reaches every other vertex in one step, so the radius is one. Its neighbors form two groups of five, with every vertex adjacent to every other vertex in its own group. That leaves no way to pick three pairwise nonadjacent neighbors, which is what a claw would require.

Of the 55 unordered vertex pairs, 30 are adjacent. The remaining 25 pair a vertex in one group with a vertex in the other, so each is two steps apart. The average distance is $(30+2\times25)/55=16/11$, just above $13/9$. This graph is a windmill, and its average distance also follows from Kooij’s earlier formula for generalized windmills. [Kooij’s paper](https://doi.org/10.1016/j.laa.2018.11.025)

## What happens at larger radii

At radius $r$, two vertices can be at most $2r$ steps apart. The proof uses Turán’s theorem to bound how many pairs can be that far apart without creating a forbidden induced star. A family of graphs with increasingly large cliques approaches the bound. For claw-free graphs, the exact supremum of the average distance is $2r-1/2$, giving counterexamples at every positive radius. [Original conjecture](https://github.com/JanPastorek/AutoGraphForge/blob/4d1a8afc99447cacd2328cca20e47b6493e8dbc5/results/survivors_by_touch.txt#L3161)
