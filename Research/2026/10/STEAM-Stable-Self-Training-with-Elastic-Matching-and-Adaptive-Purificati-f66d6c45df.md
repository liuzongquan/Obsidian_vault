---
title: "STEAM: Stable Self-Training with Elastic Matching and Adaptive Purification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.09057"
tags: ["STEAM", "跨视角地理定位", "自训练"]
---

# STEAM: Stable Self-Training with Elastic Matching and Adaptive Purification

提出无监督跨视角地理定位自训练框架STEAM，用弹性匹配与自适应净化迭代优化伪标签，University-1652上R@1与AP最优。

[阅读原文](https://arxiv.org/abs/2607.09057)

## 内容

arXiv:2607.09057v2 Announce Type: replace
Abstract: Cross-view geo-localization (CVGL) aims to perform visual localization by matching drone-view images with corresponding satellite images. Existing supervised methods rely on large-scale, manually annotated cross-view image pairs, which are costly and hard to scale. Many unsupervised approaches obtain pseudo-supervision through image-generation-based warm-up or clustering. These procedures may introduce distribution bias or propagate pseudo-label errors. To address these limitations, we propose STEAM (Stable Self-Training with Elastic Matching and Adaptive Purification), a direct self-training framework for unsupervised cross-view geo-localization. It combines end-to-end representation learning with iterative pseudo-label refinement without image-generation-based warm-up or clustering. Specifically, the Stable Spatial-Aware Module constructs image descriptors through bounded nonlinear spatial weighting. Elastic Matching combines Bidirectional Top-K Soft Matching with Dynamic Threshold Filtering to accommodate many-to-one cross-view correspondences while filtering ambiguous candidates. Adaptive Purification maintains the pseudo-label repository through Confidence-Aware Updates, Age-Aware Updates, and Expired Label Removal. These operations respectively update assignments through confidence comparisons, track consecutive epochs without agreement or successful replacement, and discard entries whose age reaches a preset limit. On University-1652, STEAM achieves the highest R@1 and AP among the compared unsupervised methods in both retrieval directions. It also achieves competitive performance on SUES-200 and DenseUAV.
