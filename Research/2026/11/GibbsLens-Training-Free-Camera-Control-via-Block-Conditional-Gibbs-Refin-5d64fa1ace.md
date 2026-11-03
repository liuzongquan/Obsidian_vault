---
title: "GibbsLens: Training-Free Camera Control via Block-Conditional Gibbs Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11871"
tags: ["GibbsLens", "相机控制", "免训练"]
---

# GibbsLens: Training-Free Camera Control via Block-Conditional Gibbs Refinement

提出GibbsLens，通过块条件伪Gibbs细化实现免训练相机控制，在多个指标上优于基线。

[阅读原文](https://arxiv.org/abs/2605.11871)

## 内容

arXiv:2605.11871v3 Announce Type: replace
Abstract: Training-free camera control for pretrained flow-matching video generators is a partial-observation inverse problem: a depth-warped guidance video supplies noisy evidence on a subset of latent sites, which the sampler must reconcile with the pretrained prior. Existing methods struggle to balance the trade-off between trajectory adherence and visual quality and the heuristic guidance-strength tuning lacks robustness. We propose GibbsLens, which resolves this dilemma through a structural change to the sampler: each outer hard-replacement guidance step is augmented with an inner-loop block-conditional pseudo-Gibbs refinement on the unobserved complement at the same noise level, with provable convergence to the partial-observation conditional data law. To accelerate convergence on high-dimensional video latents, we exploit their conditional locality, partitioning the unobserved complement into 3D patches, each tracked by a custom mixing indicator that adaptively freezes converged patches. On RealEstate10K and DAVIS, GibbsLens attains the best FVD against all seven training-free and training-based competitors, outperforming every training-free baseline on every reported metric. Project page: https://xiye20.github.io/projects/GibbsLens/.
