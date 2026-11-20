---
title: "MS-Point: Multi-Modal Hierarchical Spectral Learning for Point Cloud Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25282"
tags: ["MS-Point", "点云", "跨模态预训练"]
---

# MS-Point: Multi-Modal Hierarchical Spectral Learning for Point Cloud Understanding

提出MS-Point在池化前对齐点特征及其邻域响应与图像特征，提升跨模态迁移。

[阅读原文](https://arxiv.org/abs/2611.25282)

## 内容

arXiv:2611.25282v1 Announce Type: new
Abstract: Point-image alignment learns useful object representations, but different local feature patterns can produce the same pooled descriptor and receive the same alignment signal. We introduce MS-Point, a cross-modal pretraining framework that directly supervises intermediate point features and their neighborhood responses. At selected encoder stages, we compute neighborhood averages and residuals before pooling and align their branch descriptors with image features. Branch-level objectives align each representation with its visual target, while cross-level consistency and adaptive fusion coordinate information across branches. A common interface of intermediate features and spatial neighborhoods supports both graph encoders and point Transformers. Evaluations across object classification, few-shot adaptation, dense prediction, and low-label scene learning demonstrate the transfer value of this design. Same-backbone comparisons and capacity-matched and computation-matched controls connect these improvements to the structure of supervision. Together, our findings support directly supervising intermediate features and neighborhood variation to learn transferable, geometry-aware representations across modalities.
