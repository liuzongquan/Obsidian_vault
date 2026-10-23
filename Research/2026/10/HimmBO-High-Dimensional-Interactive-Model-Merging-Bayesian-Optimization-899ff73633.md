---
title: "HimmBO: High-Dimensional Interactive Model-Merging Bayesian Optimization for Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30875"
tags: ["HimmBO", "模型合并", "贝叶斯优化"]
---

# HimmBO: High-Dimensional Interactive Model-Merging Bayesian Optimization for Image Generation

两阶段偏好贝叶斯优化把适配器合并扩展到1080个，图像生成量降至十分之一。

[阅读原文](https://arxiv.org/abs/2610.30875)

## 内容

arXiv:2610.30875v1 Announce Type: new
Abstract: Fine-tuning has become a common way to customize text-to-image models, leading to community collections of over 100K lightweight adapters. Adapters sharing a base model can be merged with continuous coefficients. This turns a large collection into a high-dimensional continuous design space, which recent work explores interactively using preferential Bayesian optimization (PBO). However, existing approaches are limited to a few dozen preselected adapters and require expensive image generation in every interaction round. We introduce HimmBO, a two-stage method that scales preference-driven adapter merging to much larger collections while reducing image-generation cost. Its screening stage recovers the active adapter set through level-set estimation over pre-generated images, requiring no image generation. The refinement stage then optimizes merge coefficients in the recovered low-dimensional subspace. Both stages use a style-aware kernel, allowing preference information to transfer between visually similar adapters. In simulated-user image-matching experiments, HimmBO achieves higher final similarity than all comparisons while reaching a given similarity with under one tenth of the image generations required by prior work. Its performance remains stable as the collection grows to 1080 adapters, while competing methods degrade substantially.
