---
title: "Superpixel-Based Image Segmentation Using Squared 2-Wasserstein Distances"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.17071"
tags: ["超像素", "Wasserstein距离", "图像分割"]
---

# Superpixel-Based Image Segmentation Using Squared 2-Wasserstein Distances

用Power-SLIC超像素与平方2-Wasserstein距离层次合并处理强灰度不均匀图像分割。

[阅读原文](https://arxiv.org/abs/2601.17071)

## 内容

arXiv:2601.17071v2 Announce Type: replace
Abstract: We present an efficient method for image segmentation in the presence of strong intensity inhomogeneities. The approach combines two levels of clustering: pixels are first grouped into superpixels using Power-SLIC, which admits a discrete optimal transport (OT) interpretation, and these superpixels are subsequently merged using squared 2-Wasserstein distances between their empirical distributions. We formulate the merging process as an adjacency-constrained hierarchical optimization problem with a regularized objective that accounts for the heterogeneities of previously formed regions. We establish NP-completeness of the associated global optimization problem, even for two final regions and two-bin histograms. For the proposed greedy algorithm, we prove exact recovery under suitable histogram separation conditions and derive an additive approximation bound for the regularized energy. Numerical experiments demonstrate competitive segmentation accuracy on images exhibiting substantial intensity inhomogeneity, while retaining computational efficiency.
