---
title: "When Variance Is Not an Error Map: Calibrated Uncertainty for Radiative Gaussian Splatting in Sparse-View CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.13682"
tags: ["不确定性估计", "高斯溅射", "稀疏视角CT"]
---

# When Variance Is Not an Error Map: Calibrated Uncertainty for Radiative Gaussian Splatting in Sparse-View CT

推导闭式预测矩以计算体素方差，揭示整体不确定性-误差相关会掩盖前景内误差排序问题，并提出误差定位系统。

[阅读原文](https://arxiv.org/abs/2607.13682)

## 内容

arXiv:2607.13682v5 Announce Type: replace
Abstract: Radiative Gaussian Splatting enables fast and high-quality reconstruction in sparse-view CT, but reliable localization of reconstruction errors within the imaged anatomy remains challenging. It is unclear whether current uncertainty maps can reliably indicate where the reconstruction is wrong. We investigate when uncertainty can serve as a spatial error map and present an error-localization system that predicts voxel-wise reconstruction error by combining predictive uncertainty with complementary reconstruction-derived information. Under fixed Gaussian geometry and independent rectified-Gaussian density variables, an exact closed-form predictive moment is derived in this work to enable direct computation of voxel-wise variance without repeated reconstruction sampling. The resulting uncertainty maps were evaluated over both the whole reconstruction volume and the object foreground. Experiments show that strong whole-volume uncertainty-error correspondence can conceal poor error ranking within the object foreground area. This discrepancy recurs across three tested uncertainty constructions on a 15-scene benchmark. Guided by this analysis, our system combines closed-form predictive dispersion with image, geometry, cross-method discrepancy, and projection-residual cues through a learned error predictor. The resulting system substantially improves voxel-wise error localization within the anatomy, providing a spatially resolved approach to reconstruction reliability assessment in sparse-view CT.
