---
title: "GSComplete: Gaussian Splat Completion with 2D Diffusion Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.08449"
tags: ["GSComplete", "高斯泼溅补全", "SDS"]
---

# GSComplete: Gaussian Splat Completion with 2D Diffusion Priors

结合SDS三维生成与保持损失，仅用2D扩散先验在缺失区域补全高斯泼溅并保留原始splat。

[阅读原文](https://arxiv.org/abs/2609.08449)

## 内容

arXiv:2609.08449v2 Announce Type: replace
Abstract: Gaussian splats provide a fast, high-fidelity representation for 3D objects but are often constructed from incomplete input data in practice, leaving missing regions. Existing completion methods either do not preserve the original splats or require scarcely available 3D training data. We propose GSComplete, which combines 3D generation based on Score Distillation Sampling with a novel preservation loss that encourages the original splats to be preserved where they should be visible. This effectively completes the Gaussian splat object using only 2D diffusion priors while fully preserving existing splats and generating new splats only in missing regions, without occluding the input. To evaluate our approach, we introduce a new dataset of partial Gaussian splat objects and show that GSComplete achieves significantly more accurate preservation of the input than existing methods with comparable plausibility of the completed result. Our code and dataset will be made available upon acceptance.
