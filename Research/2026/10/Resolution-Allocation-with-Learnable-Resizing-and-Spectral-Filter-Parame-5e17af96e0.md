---
title: "Resolution Allocation with Learnable Resizing and Spectral Filter Parameterization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20274"
tags: ["可学习下采样", "频谱卷积", "分辨率分配"]
---

# Resolution Allocation with Learnable Resizing and Spectral Filter Parameterization

系统研究空间域与频谱域卷积核在可学习分辨率分配下的交互，发现频谱核从保留更多空间面积中获益更大。

[阅读原文](https://arxiv.org/abs/2610.20274)

## 内容

arXiv:2610.20274v1 Announce Type: cross
Abstract: Learnable downsampling and spectral-domain filter parameterizations have each made convolutional networks more flexible, but their interaction has not been systematically examined. We bridge this gap by examining convolutional kernels learned in the spatial and spectral domains, together with learned downsampling ratios under a cropped resizing implementation. We find that spectral and spatial kernels respond differently to learned resolution allocation, with larger gains for the spectral kernel. We observe this consistently on three datasets (EuroSAT, CIFAR-10 and STL-10) and at two model sizes (differences in accuracy gain of +0.013 to +0.028 on held-out test sets). Part of this difference reflects the greater gain of the spectral kernel from retaining more spatial area, but the difference remains positive when total retained area is matched. This pattern is observed across datasets and model sizes, although its magnitude and dependence on the complexity budget vary with model size and the resizing implementation.
