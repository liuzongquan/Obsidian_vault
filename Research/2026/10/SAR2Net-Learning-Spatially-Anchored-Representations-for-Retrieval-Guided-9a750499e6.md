---
title: "SAR2Net: Learning Spatially Anchored Representations for Retrieval-Guided Cross-Stain Alignment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 60
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26217"
tags: ["SAR2Net", "跨染色配准", "病理全片"]
---

# SAR2Net: Learning Spatially Anchored Representations for Retrieval-Guided Cross-Stain Alignment

论文提出SAR2Net学习空间锚定表示，将跨染色全片图像对齐转为区域级特征检索，在严重组织形变下仍稳健。

[阅读原文](https://arxiv.org/abs/2610.26217)

## 内容

arXiv:2610.26217v1 Announce Type: new
Abstract: Achieving spatial alignment between whole-slide images(WSIs) across stains is essential for integrating morphology and molecular information, yet it remains challenging due to extreme resolution, tissue fragmentation, and large nonlinear deformations. Conventional registration pipelines depend on global pre-alignment and spatial consistency, which often collapse under such distortions. We present SAR2Net, a framework that learns spatially anchored representations and reformulates cross-stain alignment as a region-level feature retrieval problem. Instead of estimating explicit transformations, SAR2Net learns pointwise representations encoding the relative spatial relationships to tissue landmarks. Given landmarks and arbitrary coordinates, it predicts spatially anchored features that serve as deformation-invariant descriptors of tissue topology. A twostage retrieval framework then establishes correspondences between slides, even when global alignment is infeasible. Experiments on biopsy-oriented HE-IHC datasets show that SAR2Net achieves robust region-level alignment under severe tissue distortions, outperforming previous methods. Code is available at https://github.com/Shentl/SAR2Net.
