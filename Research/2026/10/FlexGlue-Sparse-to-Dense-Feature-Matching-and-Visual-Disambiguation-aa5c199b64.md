---
title: "FlexGlue: Sparse-to-Dense Feature Matching and Visual Disambiguation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32976"
tags: ["FlexGlue", "稀疏到稠密匹配", "SfM"]
---

# FlexGlue: Sparse-to-Dense Feature Matching and Visual Disambiguation

FlexGlue在稠密像素中为稀疏点搜索对应并同时判别拒绝，提升相对位姿估计、SfM与视觉定位。

[阅读原文](https://arxiv.org/abs/2610.32976)

## 内容

arXiv:2610.32976v1 Announce Type: new
Abstract: To estimate correspondences across images, existing approaches match either sparse interest points, which is highly efficient but limited by repeatability, or dense pixel grids, which is robust but expensive. Furthermore, these approaches are trained with only matching pairs and thus often fail to reject unrelated pairs that exhibit visual symmetries, which is equally important in applications like Structure-from-Motion (SfM). We bridge these gaps by introducing FlexGlue, a neural network for asymmetric sparse-to-dense matching and disambiguation. Given two images and coordinates of points in the first image, FlexGlue estimates the coordinates of the corresponding points in the second image while simultaneously rejecting the pair if non-matching. By searching for a limited set of correspondences among dense pixels, our approach is both fast and effective at both matching and disambiguation: it combines the sub-pixel accuracy of dense matching with the speed of sparse matching, while rejecting incorrect pairs with high precision. Experiments on multiple datasets show that FlexGlue pushes the Pareto frontier in relative pose estimation and significantly outperforms existing approaches for SfM and visual localization. FlexGlue is publicly available at https://github.com/cvg/flexglue .
