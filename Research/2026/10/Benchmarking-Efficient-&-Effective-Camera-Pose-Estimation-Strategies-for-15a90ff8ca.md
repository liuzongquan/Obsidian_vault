---
title: "Benchmarking Efficient & Effective Camera Pose Estimation Strategies for Novel View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.20428"
tags: ["SfM基准", "新视角合成", "相机位姿"]
---

# Benchmarking Efficient & Effective Camera Pose Estimation Strategies for Novel View Synthesis

建立面向新视角合成的SfM基准，发现减少特征可加速经典SfM，前馈初始化加经典优化最佳。

[阅读原文](https://arxiv.org/abs/2603.20428)

## 内容

arXiv:2603.20428v2 Announce Type: replace
Abstract: Novel view synthesis (NVS) approaches such as NeRFs or 3DGS can produce photo-realistic 3D scene representation from a set of images with known extrinsic and intrinsic parameters. The necessary camera poses and calibrations are typically obtained from the images via Structure-from-Motion (SfM). Classical SfM approaches rely on local feature matches between the images to estimate both the poses and a sparse 3D model of the scene, using bundle adjustment to refine initial pose, intrinsics, and geometry estimates. In order to increase run-time efficiency, recent SfM systems forgo optimization via bundle adjustment. Instead, they train feed-forward (transformer-based) neural networks to directly regress camera parameters and the 3D structure. While orders of magnitude more efficient, such recent works produce significantly less accurate estimates. To stimulate research on developing SfM approaches that are both efficient and effective, this paper develops a benchmark focused on SfM for novel view synthesis. Using existing datasets and two simple strategies for making the reconstruction process more efficient, we show that: (1) simply using fewer features already significantly accelerates classical SfM methods while maintaining high pose accuracy. (2) using feed-forward networks to obtain initial estimates and refining them using classical SfM techniques leads to the best efficiency-effectiveness trade-off. Our benchmark and code are publicly available at https://github.com/jhacsonmeza/sfm-benchmark-nvs.
