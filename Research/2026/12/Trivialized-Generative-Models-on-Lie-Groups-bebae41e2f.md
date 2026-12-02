---
title: "Trivialized Generative Models on Lie Groups"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00609"
tags: ["TGM", "李群", "生成模型"]
---

# Trivialized Generative Models on Lie Groups

提出平凡化生成模型TGM，在李代数学习路径并提升李群生成质量。

[阅读原文](https://arxiv.org/abs/2612.00609)

## 内容

arXiv:2612.00609v1 Announce Type: cross
Abstract: Many problems in diverse fields involve data that naturally live on Lie groups. However, existing Riemannian and Lie group generative models still face several limitations. Riemannian flow and consistency models often require position-dependent vector fields, and expensive geometric terms such as covariant derivatives or Euler-Arnold simulation on Lie groups without a bi-invariant metric. Existing Lie group flow models are usually tied to collinear exponential paths, while momentum-based Lie group diffusion relies on compactness assumptions and does not naturally extend to non-compact groups. To address these limitations, we propose Trivialized Generative Models (TGM), a family of generative models that learns endpoint-constrained paths in the fixed Lie algebra and lifts them to the Lie group. In particular, we propose Trivialized Flow Matching (TFM), Trivialized Consistency Models (TCM), and momentum-based extensions with endpoint correction, enabling flexible path design, simpler few-step objectives, and generation on non-compact Lie groups. We evaluate TGM on compact SO(3) benchmarks, non-compact $\mathrm{Sp}(4,\mathbb{R})$ datasets motivated by continuous quantum systems and paraxial optics, and real-world protein backbone and robot grasp generation. Across these settings, TGM improves sample quality over existing Riemannian and Lie group baselines, and is more efficient on Lie groups without a bi-invariant metric.
