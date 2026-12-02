---
title: "Boundary Adaptation for Sparse Segmentation Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00311"
tags: ["Boundary-SAM", "分割细化", "稀疏像素"]
---

# Boundary Adaptation for Sparse Segmentation Refinement

提出边界自适应的稀疏像素选择与Boundary-SAM细化架构，在自然图像、卫星与CT上一致改进分割边界。

[阅读原文](https://arxiv.org/abs/2612.00311)

## 内容

arXiv:2612.00311v1 Announce Type: new
Abstract: To be computationally efficient, segmentation networks typically predict masks at a low resolution. These coarse masks have errors concentrated along the boundary, which are particularly significant for small objects. Refinement methods have been proposed to correct these coarse masks, often updating a sparse subset of pixels for computational efficiency. Existing sparse methods use entropy for sparse pixel selection, but in high-quality segmentation networks (like SAM) high-entropy pixels do not strongly correlate with pixels that require correction. We present a novel sparse pixel selection strategy for segmentation refinement called Boundary Adaptation, and a corresponding pointwise refinement architecture called Boundary-SAM. We show the proposed sparse refinement method yields the most consistent improvements over high-quality mask-based methods across datasets of natural images, satellite images of houses, and CT scans. Code is available at https://github.com/gauenk/badapt
