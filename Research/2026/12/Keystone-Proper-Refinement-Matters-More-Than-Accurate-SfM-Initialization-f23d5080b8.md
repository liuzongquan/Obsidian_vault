---
title: "Keystone: Proper Refinement Matters More Than Accurate SfM Initialization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39121"
tags: ["Keystone", "SfM精化", "相机位姿"]
---

# Keystone: Proper Refinement Matters More Than Accurate SfM Initialization

提出Keystone用局部特征匹配多轮三角化和BA精化初始位姿，使前馈与经典SfM初始化均接近同等精度。

[阅读原文](https://arxiv.org/abs/2611.39121)

## 内容

arXiv:2611.39121v1 Announce Type: new
Abstract: Feed-forward reconstruction networks, e.g., VGGT, predict camera poses and dense geometry for a set of images in a single forward pass. They are highly efficient, making them an attractive alternative to classical Structure-from-Motion (SfM) approaches based on local feature matches. However, their camera pose estimates are clearly less accurate than those obtained by feature-based SfM. Recent work has therefore proposed increasingly elaborate pipelines that combine feed-forward predictions with classical SfM. In this paper, we explore a much simpler alternative. We take initial camera poses from any method, such as an off-the-shelf reconstruction network, and iteratively refine them with local feature matches through multiple rounds of triangulation and bundle adjustment. Scenes too large for one forward pass are predicted in two interleaved partitions of overlapping chunks, placed in a common frame by averaging similarity transformations estimated on their shared images, and then refined as a whole. Despite its simplicity, this approach, which we call Keystone, substantially improves feed-forward, classical, and hybrid initializations alike and brings them to nearly the same accuracy. In particular, the noisy poses of feed-forward networks are good enough: starting from them, Keystone outperforms both classical SfM and (significantly more complex) recent hybrid pipelines on standard benchmarks, including challenging settings involving lens distortion and long video sequences. Given its simplicity and strong results, Keystone represents a solid baseline for future research on feed- forward methods for accurate 3D reconstruction and practical SfM systems. Code and Project page: https://keystone-refine.github.io/ .
