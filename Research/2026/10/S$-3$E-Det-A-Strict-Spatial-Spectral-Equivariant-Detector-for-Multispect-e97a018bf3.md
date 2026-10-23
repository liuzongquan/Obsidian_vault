---
title: "S$^3$E-Det: A Strict Spatial-Spectral Equivariant Detector for Multispectral Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27882"
tags: ["S3E-Det", "多光谱检测", "等变网络"]
---

# S$^3$E-Det: A Strict Spatial-Spectral Equivariant Detector for Multispectral Object Detection

提出空间-光谱严格等变检测器S³E-Det，用光谱次序校准与共差等变融合提升多光谱目标检测稳定性。

[阅读原文](https://arxiv.org/abs/2610.27882)

## 内容

arXiv:2610.27882v2 Announce Type: replace
Abstract: Multispectral object detection requires detectors to exploit material-dependent spectral responses while maintaining consistent localization under geometric variations. Existing MOD detectors learn discriminative spectral representations, yet lack a unified mechanism that preserves spectral order, adapts spectral-context fusion across pyramid levels, and regulates geometric responses under rotation. To address these limitations, we propose S$^3$E-Det, a strict spatial-spectral equivariant detector that couples ordered spectral modeling with transformation-consistent prediction. Spectral Order-aware Sampling Calibration (SOSC) imposes local order constraints on input-derived spectral features through first-order variation, while Common-Differential Equivariant Fusion (CDEF) adapts spectral-context aggregation across pyramid levels. A compact Geometric Alignment Head (GAH) reconciles invariant and equivariant output properties within a unified prediction stage. Across MODA, HOD3K, and DroneVehicle, S$^3$E-Det combines high detection accuracy with a compact parameter footprint and reduced rotation-induced variation. Code is available at https://github.com/Riiluo/S3E-Det.
