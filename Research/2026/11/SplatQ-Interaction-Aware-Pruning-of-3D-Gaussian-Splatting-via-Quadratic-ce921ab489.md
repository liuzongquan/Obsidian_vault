---
title: "SplatQ: Interaction-Aware Pruning of 3D Gaussian Splatting via Quadratic Selection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.13503"
tags: ["SplatQ", "3DGS剪枝", "QUBO"]
---

# SplatQ: Interaction-Aware Pruning of 3D Gaussian Splatting via Quadratic Selection

提出3D高斯泼溅组合剪枝算法，按区域分配预算并以二次近似建模联合删除效应，在五个基准提升重建均衡性。

[阅读原文](https://arxiv.org/abs/2610.13503)

## 内容

arXiv:2610.13503v2 Announce Type: replace
Abstract: Existing 3D Gaussian Splatting (3DGS) pruning methods primarily rely on global Top-K selection based on independent importance scores, lacking regional budget control and ignoring joint deletion effects. Consequently, they cannot ensure balanced reconstruction quality across a scene. We propose SplatQ, a combinatorial pruning algorithm that coordinates regional budget allocation and joint Gaussian selection under a fixed budget. SplatQ partitions Gaussians by spatial proximity and appearance similarity into size-limited blocks, decomposing global selection into subproblems of a specific size. It then smooths importance-based block retention quotas to prevent excessive budget concentration. Finally, it constructs a quadratic approximation of joint deletion effects using the responses of representative pixel colors to changes in Gaussian opacity. Individual responses, pairwise interactions, and quota penalties are incorporated into a quadratic unconstrained binary optimization (QUBO) objective, solved using simulated annealing (SA) or a coherent Ising machine (CIM) to jointly select Gaussians. Experiments on 5 benchmarks demonstrate that SplatQ outperforms state-of-the-art pruning methods in aggregate reconstruction quality, spatial quality balance, and rendering speed. Ablations confirm that budget smoothing improves local detail reconstruction, while interaction modeling improves Gaussian selection quality under a fixed budget.
