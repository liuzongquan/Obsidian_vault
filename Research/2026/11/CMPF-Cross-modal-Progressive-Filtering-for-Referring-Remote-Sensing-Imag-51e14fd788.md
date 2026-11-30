---
title: "CMPF:Cross-modal Progressive Filtering for Referring Remote Sensing Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37033"
tags: ["CMPF", "遥感分割", "跨模态过滤"]
---

# CMPF:Cross-modal Progressive Filtering for Referring Remote Sensing Image Segmentation

提出CMPF跨模态渐进过滤网络，在多尺度上对齐并过滤指代表达式信息，用于遥感图像分割。

[阅读原文](https://arxiv.org/abs/2611.37033)

## 内容

arXiv:2611.37033v1 Announce Type: new
Abstract: Referring Remote Sensing Image Segmentation (RRSIS) aims to segment specific regions in remote sensing images guided by natural-language referring expressions. Although substantial progress has been made in improving vision-language alignment, multimodal information propagation across scales remains underexplored. Most existing methods independently construct language-aware visual representations at each scale and propagate them in a coarse-to-fine manner, but they do not explicitly distinguish which information should be transferred; consequently, expression-relevant responses and irrelevant activations are transmitted together and progressively accumulated across scales, impairing target localization in cluttered remote sensing scenes. To address this issue, we propose a cross-modality progressive filtering network (CMPF). At each scale, the CMA block aligns the referring expression with the current visual feature; the RF block then produces a referential response map that suppresses the regions inconsistent with the expression, and the filtered feature is injected into the next scale through a complementary gate, where it is aligned and filtered again. As a result, the cross-scale propagation is transformed from a one-off fusion into a progressive align-filter-transfer process. Extensive experiments on three RRSIS benchmarks demonstrate that CMPF achieves state-of-the-art performance. Code is available at https://github.com/GEK-MM/CMPF.
