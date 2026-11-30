---
title: "Sparsity-Adaptive Mixture-of-Depth for Efficient Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36226"
tags: ["SA-MoD", "视觉Token路由", "VLM加速"]
---

# Sparsity-Adaptive Mixture-of-Depth for Efficient Vision-Language Models

SA-MoD单阶段后训练学习层间视觉Token路由，在Qwen3.5-4B上最高3.95倍端到端加速。

[阅读原文](https://arxiv.org/abs/2611.36226)

## 内容

arXiv:2611.36226v1 Announce Type: new
Abstract: Vision-language models (VLMs) incur substantial computational costs during prefilling for long-context visual understanding. Many visual token reduction methods rely on fixed-budgets or predefined training schedules without sparsity-adaptivity, while content-adaptive approaches may entail train-inference discrepancies, complex training pipelines, or incompatibility with progressive sparsification. We propose Sparsity-Adaptive Mixture-of-Depth (SA-MoD), a single-stage post-training framework that progressively learns content-adaptive, layer-wise visual token routing through a dense-to-sparse transition, by integrating The Parameterized Thresholding Mechanism, RouterNorm, and Density-aware Regularization. We adopt On-Policy Distillation as the training objective and introduce Online Hidden-State Alignment (OHiSA), which aligns teacher and student hidden representations conditioned on the student's sparse trajectory, to provide reliable layer-wise supervision. Extensive experiments on Qwen3.5-4B across 12 image and 5 video understanding benchmarks demonstrate that SA-MoD retains 99.60% and 95.57% of the dense model's performance on image tasks with 25% and 5% vision-token retention, respectively, while preserving 97.78% and 96.77% of the dense model's performance on video tasks at 25% and 10% retention, respectively. For efficiency, SA-MoD achieves up to 3.95$\times$ end-to-end speedup. These results demonstrate the potential of SA-MoD for efficient VLM inference under long visual contexts.
