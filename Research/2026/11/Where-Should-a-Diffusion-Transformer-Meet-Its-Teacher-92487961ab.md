---
title: "Where Should a Diffusion Transformer Meet Its Teacher?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24380"
tags: ["AdaREPA", "扩散Transformer", "表征对齐"]
---

# Where Should a Diffusion Transformer Meet Its Teacher?

提出AdaREPA在线路由框架，根据梯度兼容性动态选择监督层，加速DiT训练并提升ImageNet-256生成质量。

[阅读原文](https://arxiv.org/abs/2611.24380)

## 内容

arXiv:2611.24380v1 Announce Type: new
Abstract: Representation Alignment (REPA) significantly accelerates Diffusion Transformer training by guiding intermediate student features with a pretrained visual teacher, yet existing methods typically attach supervision to a single fixed layer. As student representations evolve, however, we find that the most effective layer for alignment varies across training stages. To track this evolving layer suitability online without costly search, we measure gradient compatibility between the flow-matching and alignment objectives, and propose AdaREPA, an online routing framework that adaptively selects the supervision layer as training progresses. AdaREPA uses a softmax distribution over smoothed layer compatibility scores to sample a layer for alignment at each training step. This probabilistic routing adapts teacher supervision to the student's changing learning needs, with minimal training overhead and no additional inference cost. On ImageNet-256, AdaREPA accelerates convergence and improves generation quality across model sizes, while revealing how the most suitable layers for supervision shift over training.
