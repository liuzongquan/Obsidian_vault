---
title: "MHFNet: Multi-Hypothesis Fusion Network for Dichotomous Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38399"
tags: ["MHFNet", "二分图像分割", "多假设融合"]
---

# MHFNet: Multi-Hypothesis Fusion Network for Dichotomous Image Segmentation

提出两阶段多假设融合网络精化冻结生成器的多个掩码，DIS-TE上加权F指标由0.8915升至0.9054。

[阅读原文](https://arxiv.org/abs/2611.38399)

## 内容

arXiv:2611.38399v1 Announce Type: new
Abstract: Dichotomous image segmentation (DIS) requires accurate delineation of foreground objects with intricate boundaries and fine structures. Multi-hypothesis segmentation models produce alternative masks, but standard inference selects a single candidate using an image-level quality score, leaving the spatial information in the other candidates unused. We introduce the Multi-Hypothesis Fusion Network (MHFNet), a two-stage framework that refines the joint predictions of a frozen S3OD generator. Three masks generated at $2048\times2048$ are resized to $1024\times1024$ and concatenated with the RGB image. A hierarchical Swin Transformer, cross-scale attention, and coarse-to-fine decoder learn a refined mask. A mean-hypothesis confidence constraint preserves high-confidence foreground and background assignments and restricts corrections to intermediate-confidence pixels. On the 2,000-image DIS-TE benchmark, MHFNet improves weighted $F$-measure from $0.8915$ to $0.9054$ and reduces mean absolute error from $0.0277$ to $0.0255$ relative to predicted selection from the same retrained generator. Maximum $F$-measure, structure measure, and mean enhanced-alignment measure also improve on all four test subsets. A constraint audit shows that $6.3\%$ of pixels are editable, while $0.84\%$ of all pixels are incorrectly locked, exposing a limit of hard confidence constraints. These results show consistent gains from the complete refinement pipeline and motivate further study of multi-hypothesis conditioning.
