---
title: "CGOcc: Learning Cross-Gaussian Dependencies for 3D Semantic Occupancy Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15692"
tags: ["CGOcc", "语义占用", "跨高斯依赖"]
---

# CGOcc: Learning Cross-Gaussian Dependencies for 3D Semantic Occupancy Prediction

提出CGOcc，将类条件二阶跨高斯交互显式引入高斯到体素的语义读出，在nuScenes上取得最佳3D语义占用性能。

[阅读原文](https://arxiv.org/abs/2611.15692)

## 内容

arXiv:2611.15692v2 Announce Type: replace
Abstract: In Gaussian-based semantic occupancy prediction, overlapping primitives can provide ambiguous class predictions, making their joint interpretation important for voxel classification. However, existing methods using spatially weighted mixtures neglected explicit modeling of cross-primitive dependencies, limiting the readout's ability to utilize category-specific relational evidence. Hence, we introduce CGOcc, the first supervised multi-camera framework that explicitly incorporates class-conditional second-order Cross-Gaussian interactions into Gaussian-to-voxel semantic readout for 3D semantic Occupancy prediction. CGOcc integrates appearance and geometric observations to refine Gaussian states and encodes cross-Gaussian dependencies in a diagonal-plus-low-rank representation. To incorporate these dependencies into voxel classification, CGOcc utilizes a class-conditional projection to extract diagonal and signed cross-Gaussian statistics without constructing a dense dependency matrix. The readout then refines occupied-class probabilities using these statistics while preserving a learned reference's occupied mass and free probability. Extensive experiments on nuScenes demonstrate CGOcc achieves state-of-the-art performance, with larger gains at high Gaussian overlap and improved predictions near boundaries. Ablation studies validate the effectiveness of covariance-aware prediction and support its synergy with geometric interaction.
