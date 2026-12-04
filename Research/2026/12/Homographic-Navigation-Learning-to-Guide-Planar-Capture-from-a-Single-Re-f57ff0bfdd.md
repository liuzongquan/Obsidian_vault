---
title: "Homographic Navigation: Learning to Guide Planar Capture from a Single Reference Image"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04993"
tags: ["单应导航", "平面目标", "稀疏关键点"]
---

# Homographic Navigation: Learning to Guide Planar Capture from a Single Reference Image

HomoNav从单张参考图出发，用合成数据自举与两段推理实现平面目标识别与高精度单应对齐导航。

[阅读原文](https://arxiv.org/abs/2612.04993)

## 内容

arXiv:2612.04993v1 Announce Type: new
Abstract: Planar alignment is usually solved after capture, by estimating a homography between an arbitrary image and a reference. We instead consider homographic navigation: guiding the camera itself to a prescribed view of a planar target, specified by a single reference image. We focus on the perception core of such guidance, i.e. recognizing the artifact and estimating its homography.
From the single annotated reference image, we generate unlimited synthetic training data via homographic augmentation and train a single-shot model for joint recognition and localization of multiple artifacts (physical objects with a rectangular planar target) through sparse keypoint prediction. This initial model then pseudo-labels frames harvested from unlabeled in-the-wild videos, allowing it to bootstrap itself by gradually learning from increasingly difficult real data. To address precision under limited model input resolution, we introduce a two-pass inference scheme with global detection followed by localized refinement, and a Stable Warp training strategy that significantly improves accuracy, particularly in the high-precision regime.
Experiments on a new benchmark of real smartphone captures of 23 artifacts show that HomoNav clearly outperforms a broad range of sparse and dense matchers in overall accuracy, although it operates on strongly downscaled inputs and must also recognize the artifact.
