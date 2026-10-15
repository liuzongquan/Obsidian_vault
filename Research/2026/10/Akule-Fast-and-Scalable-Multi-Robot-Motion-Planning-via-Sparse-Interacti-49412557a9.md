---
title: "Akule: Fast and Scalable Multi-Robot Motion Planning via Sparse Interaction Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14248"
tags: ["Akule", "多机器人规划", "稀疏交互扩散"]
---

# Akule: Fast and Scalable Multi-Robot Motion Planning via Sparse Interaction Diffusion

提出Akule稀疏交互扩散框架，用成对修正模型、上下文选择器与组合器扩展冻结单机器人先验，在多机器人规划基准上取得最高25倍完整规划器加速并支持至256台机器人。

[阅读原文](https://arxiv.org/abs/2610.14248)

## 内容

arXiv:2610.14248v1 Announce Type: cross
Abstract: Diffusion models provide expressive trajectory priors for multi-robot motion planning (MRMP), but scaling them to large teams requires coordinating individual motions without expensive joint computation. We introduce Akule, a sparse interaction diffusion framework that augments a frozen single-robot prior with three learned modules: a reusable pairwise correction model $R\_{\phi}$, a contextual selector $U\_{\psi}$ that determines which corrections to evaluate, and a composer $G\_{\omega}$ that combines their effects through context-dependent signed weights. This decomposition separates which interactions merit computation from how their effects should be combined into coordinated denoising updates. We train $R\_{\phi}$ using matched pairwise trajectory optimizations, then learn $G\_{\omega}$ and $U\_{\psi}$ from physically optimized joint trajectories without requiring a prescribed ground-truth interaction graph. The resulting joint proposals are passed to a downstream search-based planner for validation and repair. Across diverse MRMP benchmarks, Akule achieves competitive planning success, complete-planner speedups of up to $25\times$, zero-shot population transfer, and successful planning with up to $256$ robots. Ablations further demonstrate that learned selection and composition reduce pre-repair conflicts and downstream repair effort relative to heuristic selection and uniform summation.
