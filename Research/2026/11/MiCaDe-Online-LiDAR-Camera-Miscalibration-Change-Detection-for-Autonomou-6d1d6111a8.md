---
title: "MiCaDe: Online LiDAR-Camera Miscalibration Change Detection for Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04912"
tags: ["MiCaDe", "LiDAR相机标定", "变化检测"]
---

# MiCaDe: Online LiDAR-Camera Miscalibration Change Detection for Autonomous Driving

利用跨模态检测框几何一致性做序贯变化检测，在线发现相机-LiDAR外参漂移。

[阅读原文](https://arxiv.org/abs/2611.04912)

## 内容

arXiv:2611.04912v1 Announce Type: new
Abstract: Reliable multi-sensor perception in autonomous vehicles requires accurate calibration between cameras and LiDAR. However, calibration drift is often unavoidable in long-term deployments: vibrations, thermal effects, and minor mechanical shocks may alter the relative pose between sensors, leading to systematic errors in downstream fusion tasks. We propose MiCaDe (Miscalibration Change Detection), an online solution detecting when the extrinsic LiDAR-camera calibration parameters are no longer accurate by means of sequential change detection. MiCaDe requires no calibration targets, or modification of the perception stack, providing low false-alarm rates with negligible computational overhead. Our key insight is that 3D and 2D bounding boxes produced by standard object detectors should remain geometrically consistent under correct calibration. By matching cross-modal detections, we derive geometric consistency metrics that serve as sensitive indicators of extrinsic drift. These metrics are aggregated into fixed-size batches and scored against a reference distribution, producing a likelihood stream that is monitored by a Change Point Model (CPM). Crucially, the CPM accumulates statistical evidence over time, enabling detection of subtle drifts that would otherwise go unnoticed. Experiments on multiple long-sequence datasets and on a real-world dataset with physically induced miscalibration confirm reliable detection under diverse conditions. Code available at: https://github.com/CarloSgaravatti/MiCaDe.
