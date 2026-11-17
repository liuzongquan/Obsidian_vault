---
title: "The Mask Is Not the Object: Volumetric Supervision for 3D Gaussian Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21383"
tags: ["VODA", "3DGS分割", "体积监督"]
---

# The Mask Is Not the Object: Volumetric Supervision for 3D Gaussian Segmentation

指出渲染掩码监督无法覆盖遮挡高斯，提出基于局部深度的体积监督目标，并给出Removal-3D基准与深度误差指标。

[阅读原文](https://arxiv.org/abs/2611.21383)

## 内容

arXiv:2611.21383v1 Announce Type: new
Abstract: 3D Gaussian Splatting enables object-level operations on Gaussian primitives, yet existing segmentation methods are largely trained and evaluated through rendered views. This mismatch can produce accurate rendered masks from incomplete 3D selections since alpha-blended feature supervision concentrates learning on dominant contributors while leaving occluded or low-contribution Gaussians weakly supervised. We propose VODA, a plug-and-play supervision objective that exploits local depth structure to group per-pixel contributors and directly supervises all Gaussians in selected depth clusters, bypassing contribution-weighted gradient delivery. To evaluate volumetric completeness, we introduce Removal-3D, a synthetic object-removal benchmark, and the Removal Depth Error (RDE), a metric comparing predicted and ground-truth depth changes. Across four rendering-based baselines, VODA consistently improves volumetric segmentation on Removal-3D while maintaining or improving performance on LERF and ScanNet. Further analysis shows that VODA recovers lower-contribution Gaussians, while simple gradient reweighting and spatial propagation fail to reproduce comparable gains.
