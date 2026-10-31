---
title: "What Pixels Are Enough? SEAMS: Sufficiency Saliency via MSE-Preservation Soft-Masks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.09164"
tags: ["SEAMS", "充分性显著图", "软掩码"]
---

# What Pixels Are Enough? SEAMS: Sufficiency Saliency via MSE-Preservation Soft-Masks

提出SEAMS通过保留模型输出的软掩码优化生成充分性显著图，无需辅助干扰数据集。

[阅读原文](https://arxiv.org/abs/2607.09164)

## 内容

arXiv:2607.09164v2 Announce Type: replace
Abstract: Saliency maps are most useful when they identify the image regions that are sufficient to preserve a model's behaviour. We introduce SEAMS, a sufficiency-based saliency method that directly optimises a soft mask using a preservation objective. Given a frozen differentiable model output, such as a class probability, CLS embedding, or token representation, SEAMS searches for a compact mask that preserves the selected output. The approach relies on a simple optimisation framework based on soft masks, a learnable budget, and a three-way image composite generated entirely from the query image. As a result, it requires no auxiliary distractor dataset, architecture-specific attribution mechanism, or differentiable top-k relaxation. Experiments with frozen ViT-S/16 and ConvNeXt models show that the same optimisation pipeline can generate object-level, class-conditioned, and token-level explanations by changing only the preserved target. The resulting masks are compact, interpretable, stable across random initialisations, and competitive on insertion and deletion benchmarks. Our results also indicate that different architectures often rely on different sufficient evidence while achieving similar preservation fidelity, highlighting the architecture-dependent nature of visual explanations.
