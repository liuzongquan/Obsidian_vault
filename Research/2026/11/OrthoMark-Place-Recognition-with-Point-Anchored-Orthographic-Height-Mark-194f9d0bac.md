---
title: "OrthoMark: Place Recognition with Point-Anchored Orthographic Height Mark"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20570"
tags: ["OrthoMark", "LiDAR位置识别", "免训练"]
---

# OrthoMark: Place Recognition with Point-Anchored Orthographic Height Mark

提出OrthoMark，用BEV极坐标频谱检索候选、以点锚定高度柱验证位姿，KITTI上无3D配准方法中AP最高。

[阅读原文](https://arxiv.org/abs/2611.20570)

## 内容

arXiv:2611.20570v1 Announce Type: cross
Abstract: LiDAR place recognition provides the loop closures of Simultaneous Localization and Mapping(SLAM). Perspective from Z-axis, a gravity-aligned scan is an orthographic map of the scene, and a revisit from another position and heading moves this map rigidly in the plane, a motion that a polar Fourier spectrum ignores and phase correlation recovers. Along the vertical, the heights of the returns describe the structures, but which heights are observed depends on the range, because the sensor's vertical field of view cuts nearby structures low; height thus misleads a global key, yet is decisive once two scans are aligned and compared cell by cell where they overlap. We present \method, a training-free method built on one principle: two LiDAR scans can only be compared through features computed from the same geometric surfaces in both scans. \method retrieves candidates with a translation- and rotation-invariant polar spectrum of the bird's-eye view (BEV), 1.9,KB per keyframe, and verifies each candidate by estimating its planar pose through phase correlation and scoring it with \emph{point-anchored height columns}: every BEV cell keeps a 16-bit mask of the heights of its own returns; within a session, the score is weighted by the expected overlap of the two scans' sensing ranges, computed from their distance. We show that this vertical link pays off in verification but hurts in retrieval, where what a height slice contains depends on the range to the structure. For single robot, \method has the highest AP of the training-free methods without 3D registration on the KITTI development sequences; across robots, on all multi-robot sequences, it matches or exceeds RING++ at 1/350 of its descriptor size and closes more inter-robot loops than the learned BEVPlace++ on all tests.
