---
title: "Oriented Semi-DETR for Semi-Supervised Aerial Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21223"
tags: ["Semi-DETR", "旋转框检测", "半监督"]
---

# Oriented Semi-DETR for Semi-Supervised Aerial Object Detection

针对旋转框参数到矩形的二对一歧义，提出交换对齐目标选择与不变匹配代价，DOTA-v2.0各标注比例均优。

[阅读原文](https://arxiv.org/abs/2611.21223)

## 内容

arXiv:2611.21223v1 Announce Type: new
Abstract: Semi-supervised object detection has recently been extended to DETR, where oriented boxes introduce an ambiguity that does not arise for axis-aligned boxes: the map from parameters to rectangles is two-to-one, since $(c\_x,c\_y,w,h,\theta)$ and $(c\_x,c\_y,h,w,\theta+\pi/2)$ denote the same rotated rectangle. Losses and matching costs are computed from the parameters, so two boxes that coincide in space can be far apart in the metric that drives training. A correctly localized student box is then penalized by the regression loss, and the inflated matching cost leads the Gaussian mixture model (GMM) filter to discard it. We propose Oriented Semi-DETR, which removes this ambiguity wherever a pseudo box enters training. Swap-aligned Target Selection regresses towards the encoding closer to the student prediction. A Swap-invariant Reliability Cost minimizes over the two encodings inside the matching cost, so the filter decides on geometry alone. Swap-aware Pseudo-label Denoising starts denoising earlier, ramps its loss weight linearly, and weights each query by the teacher score and encoding margin. All three are parameter-free and require no additional forward pass. Across all label ratios of DOTA-v2.0, Oriented Semi-DETR outperforms DETR-based supervised and semi-supervised baselines, with the largest gains at the strict IoU threshold.
