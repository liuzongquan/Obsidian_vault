---
title: "Learning Geometry-Aware Spatio-Temporal Representations for Depth-Enhanced Visual Relocalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38215"
tags: ["DepthLoc", "视觉重定位", "深度估计"]
---

# Learning Geometry-Aware Spatio-Temporal Representations for Depth-Enhanced Visual Relocalization

提出DepthLoc引入预训练单目深度估计与几何引导注意力融合，提升稀疏纹理场景下的位姿回归。

[阅读原文](https://arxiv.org/abs/2611.38215)

## 内容

arXiv:2611.38215v1 Announce Type: new
Abstract: Visual relocalization aims to estimate 6-DoF camera pose from images. It plays an important role in mobile robotics and Augmented/Mixed Reality. Absolute Pose Regression (APR) provides an efficient method by directly regressing images to poses without explicit scene databases. However, most existing APR methods primarily depend on appearance-based features and lack explicit geometric information, limiting reliability in texture-sparse or dynamically changing environments. Depthloc is proposed, a depth-inferred visual relocalization framework. DepthLoc leverages a pretrained monocular depth estimator to extract dense geometric information from images. Introduced Geometry-Guided Attention Fusion (GAF) module integrates Depth-based and RGB-based feature, which expands the spatial perception capability. Building upon the geometry-enriched representations, jointed spatio-temporal graph diffusion is further introduced to get motion-consistent feature representations for pose regression. Extensive experiments on challenging benchmarks demonstrate that DepthLoc achieves competitive performance across large-scale outdoor self-driving environments.
