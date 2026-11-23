---
title: "Backbone-Specific LoRA Geometry: Orthogonality, Superposition, and Provenance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27201"
tags: ["LoRA几何", "跨骨干共享", "CLIP"]
---

# Backbone-Specific LoRA Geometry: Orthogonality, Superposition, and Provenance

研究LoRA更新的骨干特异性几何并提出余弦相似度识别来源骨干，共享求和精度接近独立适配器。

[阅读原文](https://arxiv.org/abs/2611.27201)

## 内容

arXiv:2611.27201v1 Announce Type: new
Abstract: Sharing one low-rank adaptation (LoRA) update across pretrained models simplifies deployment. Composition methods typically combine updates from a common backbone, while cross-model transfer transforms updates for a target backbone. The conditions for sharing updates across backbones while preserving accuracy and distinguishing individual contributions remain unclear. Our idea is to use backbone-specific update directions as signatures of their training backbones. We derive a cross-backbone correlation bound from attention symmetries and equivariant LoRA learning under independent, uniform pretrained feature orientations. A local gradient-flow model explains positive mean correlation between independent runs on the same backbone and task. These patterns motivate cosine-based backbone identification and inner-product tests for registered-adapter reuse without coordinate alignment. Experiments on CLIP backbones show that shared sums achieve nearly the same mean accuracy as separate adapters. Cosine scores reliably identify source backbones across the evaluated tasks. Registered adapters remain detectable in sums of adapters from different backbones.
