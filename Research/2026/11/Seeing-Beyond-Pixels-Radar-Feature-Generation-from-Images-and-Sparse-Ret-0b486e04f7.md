---
title: "Seeing Beyond Pixels: Radar Feature Generation from Images and Sparse Returns"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28119"
tags: ["VRTG", "雷达特征生成", "相机-雷达融合"]
---

# Seeing Beyond Pixels: Radar Feature Generation from Images and Sparse Returns

提出VRTG用图像和稀疏雷达点生成任务相关雷达特征，仅需每帧四个雷达点接近全雷达性能。

[阅读原文](https://arxiv.org/abs/2611.28119)

## 内容

arXiv:2611.28119v1 Announce Type: cross
Abstract: Camera-radar fusion benefits from complementary visual and geometric information but often relies on complete radar representations, leading to substantial computing overhead. However, the extent to which visual information can compensate for limited radar measurements remains insufficiently explored. Therefore, we propose Vision-informed Radar Token Generation (VRTG), which exploits cross-modal information to generate task-relevant radar features from camera images and sparse radar measurements. Specifically, VRTG first leverages image-derived object cues to select a limited number of informative radar points. It then establishes calibrated one-to-one associations between visual objects and radar returns, using matched measurements to refine object ranges while retaining visual estimates for unmatched objects. Finally, the associated object features and visual context are transformed into radar tokens compatible with existing camera-radar fusion networks. Experiments on RADIal demonstrate that VRTG achieves 90.76\% vehicle-detection F1 and 86.68\% free-space mIoU using only four radar points per frame, approaching the performance of the full-radar model.
