---
title: "Distributional Estimation of 3D Object Orientation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05063"
tags: ["SO(3)分布", "物体朝向", "等变网络"]
---

# Distributional Estimation of 3D Object Orientation

将3D物体朝向建模为SO(3)上多峰分布，用截断Wigner-D展开的等变框架在ShapeNet单次推理超越SOTA。

[阅读原文](https://arxiv.org/abs/2612.05063)

## 内容

arXiv:2612.05063v1 Announce Type: new
Abstract: The orientation of a 3D object relative to its canonical frame is often ambiguous: a symmetric object, for instance, admits multiple equally valid orientations that no single-output regressor can faithfully represent. Existing methods struggle to handle this ambiguity: they either predict a single orientation, enforce symmetry only under pre-defined group assumptions, or rely on costly test-time augmentation to make their predictions robust. We propose a distributional approach that models 3D object orientation as a distribution over SO(3), accommodating both finite and continuous groups without any group-specific architectural bias. To this end, we develop an SO(3)-equivariant framework in which a truncated Wigner-D expansion encodes multiple valid orientations as a continuous, multi-modal distribution. On the ShapeNet benchmark, our method surpasses the prior state of the art across all categories under single-pass inference. Without test-time rotation augmentation, it also matches the accuracy of the prior state of the art with 50-vote test-time augmentation to within 0.5 percentage points at roughly 12x lower latency, showing that explicit distributional modeling is both accurate and efficient.
