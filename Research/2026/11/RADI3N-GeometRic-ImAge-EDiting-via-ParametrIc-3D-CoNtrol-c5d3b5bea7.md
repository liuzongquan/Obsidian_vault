---
title: "RADI3N: GeometRic ImAge EDiting via ParametrIc 3D CoNtrol"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40973"
tags: ["RADI3N", "部件级编辑", "3D控制"]
---

# RADI3N: GeometRic ImAge EDiting via ParametrIc 3D CoNtrol

提出带参数化3D控制的部件级图像编辑框架，用协方差平滑抑制形变不连续并做无反转选择性纹理迁移。

[阅读原文](https://arxiv.org/abs/2610.40973)

## 内容

arXiv:2610.40973v1 Announce Type: new
Abstract: Recent diffusion-based methods have substantially advanced image editing, yet parametric 3D control at the part level remains challenging. Existing approaches either operate on whole objects with manual rigging, or revert to 2D handles at the part level. They also struggle to model appearance and texture under large transformations, leading to unrealistic outputs in geometry-intensive edits. To address these limitations, we introduce RADI3N, a framework for semantically-grounded part-aware object manipulation with parametric 3D control. Our CS-ARAP deformation module suppresses rotation-field discontinuities at part boundaries via neighborhood covariance smoothing, producing structurally consistent deformations under complex part-level edits. We further introduce an inversion-free selective texture transfer mechanism that suppresses high-frequency positional biases and scales up low-frequency semantic cues within cross-image attention. This eliminates strict spatial bias and supports semantic matching, allowing source appearance to follow the edited part onto its new geometry. Experiments demonstrate that RADI3N achieves state-of-the-art performance in geometric fidelity, viewpoint consistency, and controllability.
