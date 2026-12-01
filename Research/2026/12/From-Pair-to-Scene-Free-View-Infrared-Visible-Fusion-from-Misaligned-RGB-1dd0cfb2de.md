---
title: "From Pair to Scene: Free-View Infrared-Visible Fusion from Misaligned RGB-IR Observations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39262"
tags: ["自由视角IVF", "RGB-IR融合", "3D高斯"]
---

# From Pair to Scene: Free-View Infrared-Visible Fusion from Misaligned RGB-IR Observations

提出Beyond3D由粗到细联合优化配准与3D高斯表示，从错配多视图RGB-IR合成自由视角红外可见光融合图像。

[阅读原文](https://arxiv.org/abs/2611.39262)

## 内容

arXiv:2611.39262v1 Announce Type: new
Abstract: Pairwise infrared-visible image fusion (IVF) combines visible and thermal information at captured viewpoints but does not directly support fused rendering along user-defined camera trajectories. We study free-view IVF as a scene-level task that synthesizes fused images at arbitrary user-defined viewpoints from approximately paired but residually misaligned multi-view RGB-IR observations of a static scene. Joint optimization faces two coupled challenges: undesirable co-adaptation between registration and scene representation, and the tension between accommodating modality-dependent spatial responses and maintaining the cross-modal correspondence needed for fusion. We propose Beyond3D, a coarse-to-fine scene-level fusion framework that jointly optimizes registration, a 3D Gaussian scene representation, and view-conditioned fusion weights to learn a fusion field. The coarse stage establishes shared geometry through alternating registration and representation updates, with fixed-reference consensus constraining their co-adaptation. The fine stage introduces paired RGB and IR children with bounded spatial variation around canonical parent Gaussians to accommodate modality-dependent spatial responses. Gaussian- and ray-level correspondence constraints regularize the parent-defined cross-modal association needed for fusion. View-conditioned pre-projection fusion combines the paired appearance attributes before a single rendering pass over the canonical parent geometry. Reliability-constrained registration and RGB-protected geometry updates further stabilize refinement. Experiments demonstrate competitive fusion quality at held-out test viewpoints and coherent fused rendering along the evaluated camera trajectories. The code and data will be publicly available at https://github.com/PopC4N/FreeIVF-3D.
