---
title: "Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01372"
tags: ["风机叶片", "3D重建", "高斯泼溅"]
---

# Accurate and robust 3D reconstruction of wind turbine blade leading edges from high-resolution images

提出基于单目深度与稠密匹配的风机叶片前缘图像3D重建方法，重投影误差至少降低38%，并提出高斯泼溅损失项填补缺失区域。

[阅读原文](https://arxiv.org/abs/2612.01372)

## 内容

arXiv:2612.01372v1 Announce Type: new
Abstract: Leading edge erosion of wind turbine blades reduces energy production and blade lifetime, a growing issue with larger blades. Effective monitoring is crucial to tracking erosion and controlling maintenance costs. This paper presents an image-based 3D reconstruction method for the leading edges, targeting challenges like textureless surfaces, background motion, and limited image overlap that cause existing methods to fail. Leveraging monocular depth estimation with dense image matching within a sparse reconstruction framework enables superior accuracy and robustness compared to commercial and open-source sparse 3D reconstruction software, achieving a reduction of at least 38% in reprojection error in the conducted experiments. Furthermore, this paper proposes a loss term for Gaussian Splatting - a recent dense reconstruction paradigm - which makes it possible to obtain dense reconstructions without missing patches, in contrast to traditional methods, while maintaining fine surface detail.
