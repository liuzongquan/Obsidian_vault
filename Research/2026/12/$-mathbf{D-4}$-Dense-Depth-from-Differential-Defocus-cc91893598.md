---
title: "$\\mathbf{D^4}$: Dense Depth from Differential Defocus"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02375"
tags: ["D4", "差分离焦", "稠密深度"]
---

# $\mathbf{D^4}$: Dense Depth from Differential Defocus

提出D4框架，用物理置信度初始化与数据驱动先验把差分离焦的稀疏深度变为稠密度量深度。

[阅读原文](https://arxiv.org/abs/2612.02375)

## 内容

arXiv:2612.02375v1 Announce Type: new
Abstract: Depth from differential defocus (DfDD) is a physics-based depth estimation technique featuring high efficiency and simple optics. However, depth from defocus relies on scene texture, and existing DfDD methods produce sparse, noisy metric depth maps that lead to low accuracy when directly combined with existing depth refinement methods. In this work, we present Dense Depth from Differential Defocus ($\mathbf{D^4}$), a novel framework producing SOTA dense metric depth from a physics-based initialization and a data-driven depth prior. We combine an improved DfDD confidence equation with a physics-augmented lightweight network. Specifically, our network embeds DfDD's confidence-weighted depth map, augments a compressed ViT encoder with optics-conditioned frame-pair attention, and decodes depth with a DfDD-prompted head. We train for robustness to novel optics via on-the-fly approximate rendering and demonstrate zero-shot generalization across simulated and real-world datasets, including top-ranked performance on the real-world ZEDD benchmark.
