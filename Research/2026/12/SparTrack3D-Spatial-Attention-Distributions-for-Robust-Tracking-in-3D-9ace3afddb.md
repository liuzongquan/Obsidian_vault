---
title: "SparTrack3D: Spatial Attention Distributions for Robust Tracking in 3D"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01257"
tags: ["SparTrack3D", "3D点跟踪", "遮挡"]
---

# SparTrack3D: Spatial Attention Distributions for Robust Tracking in 3D

提出3D点跟踪器SparTrack3D，联合预测点位置与空间注意力分布以处理遮挡，并扩展遮挡帧评测，在多个基准取得SOTA。

[阅读原文](https://arxiv.org/abs/2612.01257)

## 内容

arXiv:2612.01257v1 Announce Type: new
Abstract: Tracking points in 3D through occlusion remains challenging. 2D point trackers follow points through occlusions, but cannot recover the 3D position of a hidden point. 3D trackers and feedforward 4D reconstruction models locate points from image features, so once a point is hidden their predictions drift onto the occluder. Standard evaluation rarely exposes this failure: the standard metrics score 3D positions only on visible frames, and most occluded points in the standard benchmarks are static background or are hidden only briefly. We address both the tracker and its evaluation. We propose SparTrack3D, a new 3D point tracker that jointly predicts each point's position and a spatial attention distribution over the surrounding 3D space to guide neighborhood attention. To evaluate tracking through occlusion, we extend the standard 3D tracking metrics to occluded frames and build a benchmark in the BEHAVIOR-1K simulator, in which a robot puts objects into containers and closes them, hiding the objects for long periods. On the full TAPVid-3D benchmark, Dynamic Replica, and BEHAVIOR-1K, SparTrack3D sets a new state of the art on both visible and occluded points, with the largest gains on occluded points. Project page: https://mingqij.github.io/spartrack3d/
