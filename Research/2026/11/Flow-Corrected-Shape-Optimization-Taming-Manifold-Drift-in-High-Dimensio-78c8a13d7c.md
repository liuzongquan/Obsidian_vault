---
title: "Flow-Corrected Shape Optimization: Taming Manifold Drift in High-Dimensional 3D Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.07199"
tags: ["流匹配", "形状优化", "流形漂移"]
---

# Flow-Corrected Shape Optimization: Taming Manifold Drift in High-Dimensional 3D Models

提出优化-校正交替框架，用引导流匹配将潜变量拉回有效形状流形，缓解流形漂移。

[阅读原文](https://arxiv.org/abs/2608.07199)

## 内容

arXiv:2608.07199v2 Announce Type: replace
Abstract: Optimizing 3D shapes within the latent spaces of deep generative models is fundamental to computer assisted engineering, yet remains prone to a critical failure mode we term manifold drift: the tendency of gradient-based optimization to move latent vectors away from the manifold of valid shapes. This problem is exacerbated in state-of-the-art 3D shape generative models that operate in increasingly high-dimensional latent spaces where valid shapes occupy a vanishingly small fraction of the full space. Existing mitigation strategies, including latent regularization and flow-matching approaches, either sacrifice expressiveness, demand a difficult trade-off between objective guidance and generative fidelity that remains prone to manifold drift, or are computationally infeasible to scale to modern, large-capacity 3D shape models. We introduce a novel optimizer-corrector framework that alternates between gradient steps for objective minimization and guided flow matching to drive the latent state back to the valid shape manifold. By decoupling objective minimization from flow-based correction, optimizing freely and correcting strictly, this alternating design avoids inherent trade-offs, preserving geometric validity without sacrificing expressiveness while remaining computationally feasible on modern 3D shape models. We demonstrate its effectiveness across generative priors of varying complexity, from simple vector latent spaces to large-scale architectures across a variety of downstream optimization tasks, including aerodynamic drag reduction and object compliance optimization.
