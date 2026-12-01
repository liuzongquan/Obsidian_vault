---
title: "CoHiD: Confidence-Aware Hyperbolic Image-to-LiDAR Distillation for LiDAR Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38061"
tags: ["CoHiD", "双曲空间", "LiDAR蒸馏"]
---

# CoHiD: Confidence-Aware Hyperbolic Image-to-LiDAR Distillation for LiDAR Representation Learning

提出CoHiD置信度感知双曲图像到LiDAR蒸馏，用庞加莱球半径作置信代理并做像素/超像素/全局三级对齐。

[阅读原文](https://arxiv.org/abs/2611.38061)

## 内容

arXiv:2611.38061v1 Announce Type: new
Abstract: Learning robust LiDAR representations is critical for autonomous systems, yet dense 3D annotation is expensive and difficult to scale. Image-to-LiDAR distillation offers a scalable alternative by transferring semantic knowledge from pre-trained Vision Foundation Models without requiring annotated 3D data. However, existing approaches typically align corresponding image and LiDAR features in Euclidean space and treat visual supervision uniformly, despite substantial variation in semantic specificity and correspondence reliability. We introduce CoHiD, a confidence-aware image-to-LiDAR distillation framework that operates in hyperbolic space. Specifically, we embed cross-modal features in the unit Poincar\'e ball and use hyperbolic radial distance as a confidence proxy, emphasizing informative teacher signals while suppressing uncertain ones. We further perform distillation at three complementary scales. Pixel-to-point alignment transfers fine-grained visual information, superpixel-to-superpoint alignment promotes region-level semantic consistency and reduces sensitivity to individual correspondence errors, and global alignment preserves scene-level semantic context. Together, these components enable selective and structured transfer of semantic knowledge from pre-trained vision foundation models to LiDAR representations. Extensive experiments on five large-scale autonomous driving benchmark settings demonstrate improved downstream LiDAR semantic segmentation, together with stronger robustness under corruptions and cross-domain shifts.
