---
title: "Multiscale Closing Index (MCI) for measuring structural similarity between 2D point sets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 62
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09745"
tags: ["MCI", "点集相似度", "形态学"]
---

# Multiscale Closing Index (MCI) for measuring structural similarity between 2D point sets

提出基于多尺度形态学的二维点集差异度量MCI，在扰动实验中随扰动增强单调上升。

[阅读原文](https://arxiv.org/abs/2611.09745)

## 内容

arXiv:2611.09745v1 Announce Type: cross
Abstract: We introduce Multi-scale Closing Index (MCI), a new dissimilarity measure for evaluating the alignment of two 2D point sets. MCI is bounded between 0 and 1 and is based on multiscale mathematical morphology operations, with smaller values indicating greater structural agreement. The measure was motivated by the need to assess the quality of registration between point sets representing cell populations in biological images. To evaluate its behaviour under controlled conditions, we generated synthetic point clouds from Perlin-noise-based spatial structures, following established approaches for simulating biologically plausible spatial organization. We assessed MCI between those point clouds and different transformed versions, obtained by local perturbation, point removal, translation, rotation and addition of impulsive noise. Across these experiments, the dissimilarity MCI increased gradually and consistently with perturbation severity, while showing a clear discontinuity between clouds originating from the same underlying spatial structure and point clouds generated from different structures. We further compared MCI with commonly used point-set distances, including Hausdorff-based measures and Sliced Wasserstein distance. These experiments show the ability of MCI to capture structural agreement and quantify deviations between point sets, highlighting its potential as a complementary metric for evaluating two-dimensional point-set registration.
