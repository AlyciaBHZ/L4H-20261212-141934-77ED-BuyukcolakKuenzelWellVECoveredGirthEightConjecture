# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Büyükçolak and Kuenzel’s Girth-Eight Conjecture for Well-ve-Covered Graphs

## Original statement

    There is no finite, simple, undirected, connected well-ve-covered graph $G$ with minimum degree $\delta(G)\ge 2$ and girth $g(G)=8$.

## Source or original work

    Yasemin Büyükçolak and Kirsti Kuenzel, Girth Bounds for Well-ve-Covered Graphs, 5 December 2026. Section Five, Conjecture Five dot Five, printed page nineteen.

## Definitions and assumptions

    For $v\in V(G)$, its closed neighborhood is $N_G[v]=\{v\}\cup\{w\in V(G)\mid vw\in E(G)\}$. A set $D\subseteq V(G)$ is vertex–edge dominating if every edge $uv\in E(G)$ satisfies $D\cap(N_G[u]\cup N_G[v])\ne\varnothing$. The set is independent if no two distinct vertices in it are adjacent. A vertex–edge dominating set is inclusion-minimal if no proper subset is vertex–edge dominating. The graph is well-ve-covered if all inclusion-minimal independent vertex–edge dominating sets have the same cardinality.
    
    The minimum degree $\delta(G)$ is the minimum number of neighbors of a vertex. The girth $g(G)$ is the length of a shortest cycle and is infinite for forests. Thus $g(G)=8$ means there is a cycle of length eight and there are no shorter cycles.
