---
title: "PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04049"
tags: ["PhysVerse", "4D世界模型", "可形变仿真"]
---

# PhysVerse: Deformable Simulation-Ready 4D World Modeling from Monocular Videos

PhysVerse从单目视频前馈预测深度、动态高斯与材料参数，初始化MPM形变仿真并条件化未来视频生成。

[阅读原文](https://arxiv.org/abs/2612.04049)

## 内容

arXiv:2612.04049v1 Announce Type: new
Abstract: World modeling aims to predict future observations while retaining a scene state for downstream use. Existing reconstruction and generation-centric methods mainly capture geometry and visual dynamics, and rarely represent the spatially varying material parameters a soft-body simulator requires, so the retained state cannot be used directly for deformable simulation. We present PhysVerse, a deformable simulation-ready 4D world model that links reconstruction, video generation, and deformable simulation through a shared scene state. Given monocular video, a feed-forward reconstructor jointly predicts depth, dynamic Gaussian primitives, and dense maps of Young's modulus, Poisson's ratio, and density in a single pass. The reconstructed geometry and material maps initialize MPM-based deformable simulation, while the same depth and material maps condition future video prediction. Generated frames can be passed once again through the reconstructor to recover geometry and material maps. We evaluate PhysVerse on both surgical and general robotic video benchmarks. Experiments show that the reconstructed state supports deformable rollout under MPM, and that depth and material conditioning improve video fidelity and temporal consistency.
