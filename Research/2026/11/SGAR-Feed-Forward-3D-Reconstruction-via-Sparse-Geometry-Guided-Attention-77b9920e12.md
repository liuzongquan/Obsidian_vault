---
title: "SGAR: Feed-Forward 3D Reconstruction via Sparse Geometry-Guided Attention"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26493"
tags: ["SGAR", "稀疏几何注意力", "前馈重建"]
---

# SGAR: Feed-Forward 3D Reconstruction via Sparse Geometry-Guided Attention

提出稀疏几何引导注意力SGAR，千视角下比稠密注意力快12倍且保持位姿精度。

[阅读原文](https://arxiv.org/abs/2611.26493)

## 内容

arXiv:2611.26493v1 Announce Type: new
Abstract: Feed-forward models have been very successful in 3D reconstruction with ad hoc attention designs that relate all view patches densely. However, the cost of this dense global attention grows quadratically with the number of views, preventing the model from applying to larger-scale reconstruction settings. In this paper, we argue that most dense attention computations are unnecessary from a classical structure-from-motion perspective: 3D structures stem from geometrically matching regions in 2D. We bring this principle to learning-based feed-forward reconstruction with our Sparse Geometric Attention Reconstruction (SGAR) method. In SGAR, each patch token attends to only a small set of patch tokens from other views, chosen by a lightweight learned key selection module trained to predict cross-view 3D proximity of tokens. Thus, dense global attention is replaced by much more efficient geometric-similarity-guided sparse attention. SGAR is a general method that can be applied to different feed-forward models by fine-tuning. In our experiments, we show that SGAR is the fastest among both state-of-the-art dense and sparse methods and the most accurate sparse one. It runs up to 12-times faster than dense attention at 1,000 views with stable pose accuracy where existing sparse methods fail, and shows the best performance in reconstructing more complete geometries on the same time budget.
