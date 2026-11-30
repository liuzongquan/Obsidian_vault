---
title: "ReHaSP: Relocating and harvesting structural priors for unsupervised semantic segmentation of 3D point clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36276"
tags: ["ReHaSP", "3D点云分割", "无监督分割"]
---

# ReHaSP: Relocating and harvesting structural priors for unsupervised semantic segmentation of 3D point clouds

ReHaSP把空间约束与多尺度谱分析注入伪标签和推理，提升无监督3D点云语义分割。

[阅读原文](https://arxiv.org/abs/2611.36276)

## 内容

arXiv:2611.36276v1 Announce Type: new
Abstract: Unsupervised 3D semantic segmentation discovers semantic classes in point cloudswithout labels. However, existing superpoint-based methods form pseudo-labels byclustering in feature space, without constraining superpoint merges, and predict each point independently at inference. To fill this gap, we present ReHaSP, a framework that injects structural priors into pseudo-label generation and prediction. At training time, spatially constrained clustering (SC) restricts merging to physically adjacent superpoints, while multi-scale spectral analysis (MS) enriches superpoint descriptors across parts, objects, and scene regions. This spatial constraint regularizes the enriched descriptors, and the enrichment makes the constraint highly effective. At inference time, structure-aware inference (SI) fuses per-point with superpoint-level predictions through a label-free, training-free agreement confidence. A mechanistic analysis indicates that training moves the residual errors away from spatially remote fusions and concentrates them at superpoint boundaries, where inference harvests them-a relocate-then-harvest pattern. Extensive experiments on three benchmarks, cross-dataset transfer, and training-free application of SI to other methods demonstrate that structural priors improve both training-time pseudo-labels and inference-time predictions. These gains hold across methods, transfer protocols, and all indoor benchmarks, where ReHaSP further outperforms published unsupervised methods. Code will be released soon.
