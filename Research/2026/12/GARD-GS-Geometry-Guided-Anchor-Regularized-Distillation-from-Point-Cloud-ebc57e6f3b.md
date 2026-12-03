---
title: "GARD-GS: Geometry-Guided Anchor-Regularized Distillation from Point Clouds to Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.05704"
tags: ["GARD-GS", "高斯泼溅", "点云蒸馏"]
---

# GARD-GS: Geometry-Guided Anchor-Regularized Distillation from Point Clouds to Gaussian Splatting

提出GARD-GS将稠密点云无训练转换为3DGS模型，通过合并简化与一次蒸馏保留测量几何，在基准上深度误差显著低于CityGaussianV2且高斯数更少。

[阅读原文](https://arxiv.org/abs/2608.05704)

## 内容

arXiv:2608.05704v2 Announce Type: replace
Abstract: Laser scanning captures city-scale scenes as dense point clouds with centimeter-level accuracy, yet the visual quality of these point clouds rarely matches it. 3D Gaussian Splatting (3DGS) renders in real time with high visual quality but fails to recover accurate geometry, learning it from images through a photometric loss alone. Existing methods use downsampled point clouds only to initialize or supervise this learning. This leaves much of the full density and accuracy unused. In this paper, we present GARD-GS, a method that converts a dense point cloud into a 3DGS model without training or per-scene optimization: each point receives a Gaussian whose covariance comes from the local neighborhood, so the model keeps the measured geometry. Since a single city block already yields $6.6\times10^7$ Gaussians, GARD-GS simplifies first and optimizes once: merging over many rounds, without any training, reduces the number of Gaussians to 1%. A single distillation then recovers the appearance from captured images or, without them, from renderings of the converted 3DGS model, taken at the camera poses of the data or, without poses, at views generated from the point cloud. The simplified model keeps this geometry: without any captured image, it has less than half the depth error of CityGaussianV2 on both benchmarks and, with captured images, a $4.5\times$ lower depth error on MatrixCity with $5.8\times$ fewer Gaussians.
