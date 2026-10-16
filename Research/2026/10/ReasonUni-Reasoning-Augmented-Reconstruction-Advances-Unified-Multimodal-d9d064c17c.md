---
title: "ReasonUni: Reasoning-Augmented Reconstruction Advances Unified Multimodal Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20781"
tags: ["ReasonUni", "统一多模态", "TreeGRPO"]
---

# ReasonUni: Reasoning-Augmented Reconstruction Advances Unified Multimodal Models

提出推理增强重建后训练框架ReasonUni与TreeGRPO，同步提升理解与生成能力。

[阅读原文](https://arxiv.org/abs/2610.20781)

## 内容

arXiv:2610.20781v1 Announce Type: cross
Abstract: Image-to-text (I2T) understanding and text-to-image (T2I) generation are dual tasks in unified multimodal models (UMMs). Reconstructive post-training couples these tasks, but existing reconstruction-based methods remain perception-centric and provide limited supervision for reasoning about structure, intent, and transformation. We propose ReasonUni, a reasoning-augmented reconstructive post-training framework that extends this coupling beyond perception. Given an original image and an editing instruction, the UMM first reasons about what and how to edit and describes the target state, then generates the corresponding target image conditioned on this understanding output. To jointly optimize both modules, we introduce TreeGRPO, a tree-structured reinforcement learning method that samples multiple reasoning paths and candidate images per path, then aggregates visual rewards to update both modules under a unified objective. Experiments across multiple benchmarks demonstrate consistent gains in both understanding and generation, showing that reasoning-augmented reconstruction yields genuine mutual gains for UMMs.
