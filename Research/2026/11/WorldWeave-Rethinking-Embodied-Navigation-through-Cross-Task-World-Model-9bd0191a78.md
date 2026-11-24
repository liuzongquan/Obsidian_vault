---
title: "WorldWeave: Rethinking Embodied Navigation through Cross-Task World Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28553"
tags: ["WorldWeave", "世界模型", "VLN"]
---

# WorldWeave: Rethinking Embodied Navigation through Cross-Task World Modeling

提出跨任务世界模型，用逆-前向动力学学习潜在动作共享状态转移，提升VLN与EVT。

[阅读原文](https://arxiv.org/abs/2611.28553)

## 内容

arXiv:2611.28553v1 Announce Type: new
Abstract: Mobile embodied agents continuously alter their observations through their own motion, while external dynamics further shape future interactions. Different mobile embodied tasks therefore capture complementary patterns of state evolution, yet jointly learning world dynamics across such interactions remains less explored. We investigate this problem through Vision-and-Language Navigation (VLN) and Embodied Visual Tracking (EVT), which respectively involve navigation toward a stationary goal and interaction with a moving target. We propose WorldWeave, a cross-task world model that couples shared predictive dynamics with task-specific adaptation. Instead of conditioning state transitions on heterogeneous physical actions, WorldWeave learns latent actions from observed state changes via inverse-forward dynamics, establishing a shared transition representation across tasks. The resulting future-state predictions are adaptively integrated into task-specific representations for downstream decision making. Experiments across multiple VLN and EVT benchmarks demonstrate consistent improvements over specialized baselines.
