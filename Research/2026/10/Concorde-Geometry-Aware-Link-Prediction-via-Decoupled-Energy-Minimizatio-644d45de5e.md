---
title: "Concorde: Geometry-Aware Link Prediction via Decoupled Energy Minimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36204"
tags: ["Concorde", "链接预测", "能量最小化"]
---

# Concorde: Geometry-Aware Link Prediction via Decoupled Energy Minimization

Concorde用谱锚点、混合曲率残差与切向量场解耦链接预测，在稀疏图上提升早期检索。

[阅读原文](https://arxiv.org/abs/2610.36204)

## 内容

arXiv:2610.36204v1 Announce Type: cross
Abstract: Link prediction remains difficult in sparse graphs, where diffusion heuristics lack connectivity and geometric methods suffer spectral instability when coupling learned representations with diffusion operators. We introduce Concorde, an energy-based framework that resolves this by decomposing link likelihood into three structurally decoupled branches: (i) a parameter-free spectral anchor that establishes permutation-invariant topological stability; (ii) a mixed-curvature residual on a learnable $\mathbb{H}^{d\_h}\_{c\_h} \times \mathbb{S}^{d\_s}\_{c\_s}$ product manifold, regularized by a feature-aware Ollivier-Ricci curvature proxy; and (iii) a continuous vector field on the tangent bundle of hyperbolic space for non-local structural alignment across topological gaps. The branches are fused via learned gating and trained with an N-pair ranking loss aligned with retrieval-style evaluation. Across five benchmarks spanning sparse, dense, featureless, and attributed regimes, Concorde establishes state-of-the-art early retrieval precision, nearly doubling P@10% over leading baselines in sparse settings.
