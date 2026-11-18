---
title: "Segmentation-Guided Direct Capacity Estimation of Rooftop Photovoltaics from Aerial Imagery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22076"
tags: ["屋顶光伏", "容量估计", "航拍影像"]
---

# Segmentation-Guided Direct Capacity Estimation of Rooftop Photovoltaics from Aerial Imagery

提出分割引导的Direct Head架构直接从光伏区域特征回归装机容量，在7590个法国屋顶样本上较面积密度基线降低8.7%-12.5%平均绝对误差。

[阅读原文](https://arxiv.org/abs/2611.22076)

## 内容

arXiv:2611.22076v1 Announce Type: cross
Abstract: Distribution planners need installation-level inventories of rooftop photovoltaic (PV) capacity, but interconnection records may be incomplete or spatially aggregated. Conventional image-based estimators segment PV arrays, convert the mask to physical area, and multiply by an estimated power density, coupling capacity prediction to mask-derived area. We propose Direct Head, a segmentation-guided architecture that retains U-Net segmentation and soft-mask pooling while directly regressing nonnegative capacity from PV-region features and area descriptors. We evaluate three independent runs on 7,590 French rooftop installations under the original split and a department-based holdout. Relative to a parameter-matched area-density neural model, Direct Head reduces mean absolute error by 8.7% and 12.5%, and symmetric mean absolute percentage error by 14.0% and 20.7%, respectively. Comparisons with conventional estimators, controlled architecture variants, auxiliary-loss ablations, and representative cases show that segmentation provides useful spatial evidence without requiring capacity to be determined by an area-density product.
