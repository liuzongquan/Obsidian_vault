---
title: "TriLICT: Native LiDAR Image and Camera Fusion for Robust Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38897"
tags: ["TriLICT", "LiDAR图像", "语义分割"]
---

# TriLICT: Native LiDAR Image and Camera Fusion for Robust Semantic Segmentation

提出原生LiDAR图像与相机双流融合分割框架，夜间mIoU由52.6%升至74.0%且白天持平。

[阅读原文](https://arxiv.org/abs/2611.38897)

## 内容

arXiv:2611.38897v1 Announce Type: new
Abstract: Rapid advancements in automotive LiDAR hardware, exemplified by its custom L3 digital LiDAR chip, enable high-resolution, multi-channel native LiDAR images(e.g., range, signal, reflectivity, and near-infrared), moving beyond traditional 3D-point-to-2D-image projections. As LiDAR is an active sensing modality, these representations are largely invariant to ambient illumination, providing complementary information when camera imagery is degraded under nighttime conditions. However, how to best exploit these native LiDAR images for dense prediction and fuse them with RGB imagery, remains under-explored. Hence, we present TriLICT(Tri-LiDAR Image and Camera Transformer), a dual-stream transformer framework which employs parallel encoders to process a three-channel LiDAR image alongside a camera-based RGB input for semantic segmentation. We systematically train and evaluate independent models for different modality combinations and sensing scenarios. Experiments across daytime and nighttime conditions show that our dual-fusion model achieves substantial improvements over the conventional RGB baseline in nighttime scenarios, increasing mIoU from 52.6% to 74.0% with a ViT-Base/16 backbone while matching the baseline in daytime. To facilitate further research in multimodal perception using native multi-channel LiDAR imagery, we also contribute a publicly available annotated semantic segmentation dataset featuring synchronized RGB and multi-channel LiDAR images.
