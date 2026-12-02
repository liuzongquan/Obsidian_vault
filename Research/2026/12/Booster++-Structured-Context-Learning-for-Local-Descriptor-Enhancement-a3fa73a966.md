---
title: "Booster++: Structured Context Learning for Local Descriptor Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01161"
tags: ["Booster++", "局部描述子", "特征匹配"]
---

# Booster++: Structured Context Learning for Local Descriptor Enhancement

提出轻量描述子增强器Booster++，用结构化上下文学习提升不同局部描述子的匹配鲁棒性，支持资源受限设备实时运行。

[阅读原文](https://arxiv.org/abs/2612.01161)

## 内容

arXiv:2612.01161v1 Announce Type: new
Abstract: Local feature matching is fundamental to geometric vision, yet local descriptors often lose distinctiveness under significant viewpoint and illumination changes or repetitive visual patterns. Stronger feature extractors and sophisticated matching networks can improve robustness, but often incur higher computational costs and integration complexity. Descriptor enhancement offers a lightweight alternative by refining existing descriptors without modifying downstream processing pipelines. However, existing methods rely on simplified context aggregation, limiting access to diverse contextual information for individual descriptors. To address this limitation, we propose Booster++, a lightweight descriptor enhancer based on structured context learning. Our approach organizes local features into a compact set of image-adaptive contextual primitives and models interactions among them. The feature-to-primitive associations further guide selective retrieval of relevant context for each descriptor. Extensive experiments show that Booster++ consistently improves different types of local descriptors. It enables real-time descriptor enhancement on resource-constrained devices while achieving higher accuracy and greater computational efficiency than existing descriptor enhancement methods.
