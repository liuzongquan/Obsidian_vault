---
title: "Stabilizing Consistency Training: A Flow Map Analysis and Self-Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.22679"
tags: ["一致性模型", "自蒸馏", "流映射"]
---

# Stabilizing Consistency Training: A Flow Map Analysis and Self-Distillation

从流映射视角分析一致性模型训练不稳定，并提出改进自蒸馏iSD/iSD-T。

[阅读原文](https://arxiv.org/abs/2601.22679)

## 内容

arXiv:2601.22679v3 Announce Type: replace-cross
Abstract: Consistency models have been proposed for fast generative modeling, achieving results competitive with diffusion and flow models. However, these methods exhibit instability and limited reproducibility when training from scratch, motivating subsequent work to explain and stabilize these issues. While these efforts have provided valuable insights, the explanations remain fragmented, and the theoretical relationships remain unclear. In this work, we provide a theoretical examination of consistency models by analyzing them from a flow map-based perspective. This joint analysis clarifies how training and convergence behavior can give rise to degenerate solutions. Building on these insights, we revisit self-distillation as a practical remedy for certain forms of suboptimal convergence. To avoid excessive gradient norms during its optimization, we reformulate its objective empirically, yielding improved Self-Distillation (iSD). We further extend iSD with training-time classifier-free guidance, yielding iSD-T, which improves performance and reproducibility in the studied settings. We demonstrate that iSD extends beyond image generation to diffusion-based policy learning, without reliance on pretrained diffusion models for initialization.
