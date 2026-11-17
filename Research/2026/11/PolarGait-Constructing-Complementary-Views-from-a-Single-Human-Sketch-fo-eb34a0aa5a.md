---
title: "PolarGait: Constructing Complementary Views from a Single Human Sketch for Gait Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18682"
tags: ["PolarGait", "步态识别", "人体草图"]
---

# PolarGait: Constructing Complementary Views from a Single Human Sketch for Gait Recognition

提出PolarGait从单一人体草图构造互补极坐标视图，四个基准Rank-1最高达96.6%。

[阅读原文](https://arxiv.org/abs/2611.18682)

## 内容

arXiv:2611.18682v1 Announce Type: new
Abstract: Existing multimodal gait recognition methods exploit complementary information by fusing heterogeneous representations. Whether useful complementarity can be constructed from a single representation before fusion remains less explored. We propose PolarGait, which constructs complementary views of Human Sketch through filtering and spatial reparameterization. Filter-Oriented Sketch Decomposition (FOSD) uses Gaussian smoothing to extract coherent structures and absolute residuals to capture local response differences. Gait-Oriented Polar Transformation (GOPT) combines silhouette-guided sketch normalization, a gait-oriented center, and lower-body-biased non-uniform angular sampling to construct a polar view complementary to the Cartesian representation. Silhouette provides auxiliary global body-shape information. Experiments on CCPG, SUSTech1K, CASIA-B, and Gait3D validate the framework. Under the single-Sketch setting, FOSD+GOPT improves the original Sketch baseline by 6.6% on CCPG and 4.6% on CASIA-B. The complete PolarGait achieves Rank-1 accuracies of 87.9%, 95.2%, 96.6%, and 86.4% on the four benchmarks, respectively. These results show that complementary gait information can be constructed within a single structured representation and integrated for robust gait recognition.
