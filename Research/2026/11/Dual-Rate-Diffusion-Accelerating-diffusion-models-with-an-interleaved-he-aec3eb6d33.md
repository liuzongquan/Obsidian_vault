---
title: "Dual-Rate Diffusion: Accelerating diffusion models with an interleaved heavy-light network"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18190"
tags: ["Dual-Rate", "扩散加速", "重轻网络"]
---

# Dual-Rate Diffusion: Accelerating diffusion models with an interleaved heavy-light network

提出Dual-Rate Diffusion，交替执行重上下文编码器与轻去噪模型，推理成本降2-4倍。

[阅读原文](https://arxiv.org/abs/2605.18190)

## 内容

arXiv:2605.18190v2 Announce Type: replace-cross
Abstract: Diffusion models achieve state-of-the-art generative performance but suffer from high computational costs during inference due to the repeated evaluation of a heavy neural network. In this work, we propose Dual-Rate Diffusion, a method to accelerate sampling by interleaving the execution of a heavy high-capacity context encoder and a light efficient denoising model. The context encoder is evaluated sparsely to extract high-dimensional features, which are effectively reused by the light denoising model at every step to refine the sample efficiently. This approach significantly accelerates inference without compromising sample quality. On ImageNet benchmarks, Dual-Rate Diffusion matches the performance of standard baselines while reducing computational cost by a factor of $2$-$4$. Furthermore, we demonstrate that our method is compatible with distillation techniques, such as Moment Matching Distillation, enabling further efficiency gains in few-step generation.
