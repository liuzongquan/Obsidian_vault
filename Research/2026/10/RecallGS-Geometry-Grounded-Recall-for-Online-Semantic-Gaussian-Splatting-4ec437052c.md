---
title: "RecallGS: Geometry-Grounded Recall for Online Semantic Gaussian Splatting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31293"
tags: ["RecallGS", "高斯泼溅", "开放词汇分割"]
---

# RecallGS: Geometry-Grounded Recall for Online Semantic Gaussian Splatting

提出免训练的回溯-接地-融合机制，用历史观测作非参数几何语义先验，ScanNet系列上以2.48 FPS取得强分割性能。

[阅读原文](https://arxiv.org/abs/2610.31293)

## 内容

arXiv:2610.31293v1 Announce Type: cross
Abstract: Online semantic 3D Gaussian Splatting (3DGS) enables open-vocabulary scene understanding from streaming observations. However, existing methods recover geometric context missing from image-derived semantic features using an additionally learned 3D network, incurring extra training and runtime overhead. We observe that such geometric-semantic evidence may already exist in the agent's observation history and can be retrieved rather than learned. Based on this insight, we introduce RecallGS (Geometry-Grounded Recall for Online Semantic Gaussian Splatting), a lightweight, training-free mechanism that treats past observations as a non-parametric geometric-semantic prior. RecallGS follows a recall-ground-fuse pipeline: CLIP retrieves relevant observations, alpha-compositing weights identify geometrically supported views, and aggregate their semantic features over each Gaussian's rendered footprint. On ScanNet and ScanNet++, RecallGS achieves strong semantic segmentation performance at 2.48 FPS, demonstrating that geometric-semantic context can be effectively recovered from observation history without an additional learned 3D branch.
