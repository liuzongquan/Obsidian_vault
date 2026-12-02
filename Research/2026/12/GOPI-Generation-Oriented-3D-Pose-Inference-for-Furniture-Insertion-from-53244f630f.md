---
title: "GOPI: Generation-Oriented 3D Pose Inference for Furniture Insertion from Single-View RGB-D Indoor Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06836"
tags: ["GOPI", "家具插入", "3D位姿"]
---

# GOPI: Generation-Oriented 3D Pose Inference for Furniture Insertion from Single-View RGB-D Indoor Scenes

把单视图家具插入重构为3D位姿推断加几何引导生成，迭代推断可行放置并投影为像素对齐约束，优于直接回归基线。

[阅读原文](https://arxiv.org/abs/2608.06836)

## 内容

arXiv:2608.06836v2 Announce Type: replace
Abstract: We study the problem of inserting new furniture into indoor scene images. Under masked single-view 2D image-plane conditioning, however, the physical scale of the inserted furniture relative to the scene cannot be uniquely determined, making physically grounded furniture placement underdetermined from image evidence alone. We therefore reformulate the task as a combination of 3D pose inference and geometry-guided image generation, where estimating a geometrically plausible 3D placement is essential for reliable synthesis.
To this end, we propose a two-stage framework. For 3D placement, we introduce GOPI, a generation-oriented 3D pose inference framework that addresses the underdetermined nature of single-view furniture insertion through data-driven iterative inference, producing geometrically plausible object placements. For image generation, we develop a geometry-guided conditioning strategy that projects the inferred 3D pose into the image plane as a pixel-aligned constraint, enforcing consistency between the synthesized image and the underlying 3D geometry.
Experiments validate the proposed framework from both 3D placement and image generation perspectives. For 3D placement, GOPI achieves higher overall feasibility than direct regression and an adapted PlaceIt3D baseline, with stronger collision avoidance, insertion-region compliance, and reference-pose accuracy. Its effectiveness extends to unseen scenes, replacement furniture, and independently specified insertion regions. For image generation, the inferred placements improve geometric control across furniture scales while maintaining overall image quality comparable to a matched 2D-only baseline.
