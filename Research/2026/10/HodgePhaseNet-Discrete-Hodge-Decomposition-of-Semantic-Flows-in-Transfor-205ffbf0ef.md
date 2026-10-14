---
title: "HodgePhaseNet: Discrete Hodge Decomposition of Semantic Flows in Transformer Attention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14971"
tags: ["Hodge分解", "注意力流", "语义环流"]
---

# HodgePhaseNet: Discrete Hodge Decomposition of Semantic Flows in Transformer Attention

提出HodgePhaseNet，对Transformer注意力中的语义流做离散Hodge分解。

[阅读原文](https://arxiv.org/abs/2610.14971)

## 内容

arXiv:2610.14971v1 Announce Type: cross
Abstract: WavePhaseNet introduced frequency-resolved semantic representations, QuantumPhaseNet introduced gauge-covariant phase connections, and ModularPhaseNet made a finite cyclic phase channel and its cycle holonomy computable in an ordinary Transformer. These constructions are complementary, yet they do not by themselves separate an observed collection of pairwise relations into a globally consistent direction, circulation around local compositions, and circulation that persists around a larger unfilled cycle. HodgePhaseNet addresses this separation by representing semantic transitions as an antisymmetric real-valued 1-cochain on a finite oriented simplicial complex. With vertex-edge incidence matrix $B\_1$ and edge-face incidence matrix $B\_2$, every such field has a unique orthogonal decomposition $\Omega = B\_1^T\Phi + B\_2\Psi + H$, where $B\_1H=0$ and $B\_2^TH=0$. The three component fields are unique even when their potentials are not. We give explicit projectors, a sparse implementation, integrability and gauge results, a verified numerical example, and a redesigned attention interface. The attention bias is defined on allowed ordered query-key pairs, remains consistent under arbitrary choices of edge orientation, and preserves a decoder's causal information boundary by constructing its complex from the visible prefix. Gauge invariance of the attention output is conditional on using invariant or appropriately compensated features. A simple difference of vertex embeddings has no coexact or harmonic component; a genuine relation encoder is therefore indispensable. Local circulation is not automatically contradiction, and harmonic flow is not automatically missing knowledge. These interpretations and any reduction in factual error require controlled empirical evaluation. This paper presents a mathematical and architectural proposal, not external natural-language performance results.
