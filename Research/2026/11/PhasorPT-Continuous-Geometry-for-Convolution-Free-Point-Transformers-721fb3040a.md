---
title: "PhasorPT: Continuous Geometry for Convolution-Free Point Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37160"
tags: ["PhasorPT", "点云Transformer", "相量注意力"]
---

# PhasorPT: Continuous Geometry for Convolution-Free Point Transformers

提出PhasorPT无卷积点云Transformer，用连续坐标相量池化与相量注意力建模几何。

[阅读原文](https://arxiv.org/abs/2611.37160)

## 内容

arXiv:2611.37160v1 Announce Type: new
Abstract: Most state-of-the-art 3D point cloud backbones are hybrids that combine attention with sparse convolutions. While the convolutions supply local geometry, they add architectural complexity, hinder deployment, and tie the network to a discrete voxel grid. Convolution-free point transformers avoid these costs, yet they still trail the hybrids when trained on a single dataset with matched supervision. Dropping the convolutions frees the network from the voxel grid, but we hypothesize that current convolution-free backbones do not fully exploit the continuous point geometry. Pooling the points onto voxels discards their sub-voxel positions, and in attention, positions only influence where a query attends, while the values it aggregates carry no information about where they come from. We address both with operators built on phasors of the continuous point coordinates. Phasor pooling embeds each token from the exact positions of its points, and phasor attention makes the values geometry-aware while staying compatible with efficient attention kernels. Building on both, PhasorPT is a convolution-free point transformer that operates on continuous coordinates throughout. It matches or exceeds the hybrid PTv3 on multiple indoor and outdoor datasets with half its parameters and without a single convolution. With additional supervision from a convolutional teacher trained on the same data, it surpasses all baselines on ScanNet, ScanNet200, and SemanticKITTI.
