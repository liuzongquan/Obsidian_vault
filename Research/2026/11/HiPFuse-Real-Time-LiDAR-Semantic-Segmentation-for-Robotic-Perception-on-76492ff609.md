---
title: "HiPFuse: Real-Time LiDAR Semantic Segmentation for Robotic Perception on Edge Devices"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14025"
tags: ["HiPFuse", "LiDAR分割", "边缘设备"]
---

# HiPFuse: Real-Time LiDAR Semantic Segmentation for Robotic Perception on Edge Devices

提出HiPFuse点-BEV融合框架，在Jetson AGX Orin上以14.2 FPS达63.7% mIoU。

[阅读原文](https://arxiv.org/abs/2611.14025)

## 内容

arXiv:2611.14025v1 Announce Type: new
Abstract: Real-time robotic perception requires accurate LiDAR semantics under limited resources. Bird's-eye-view (BEV) aggregation is efficient but can mix differently labeled surfaces in columns. We present HiPFuse, a point-BEV fusion framework that exchanges point and height-partitioned BEV features across horizontal scales, combining point-wise detail with 2D spatial context from one LiDAR scan. Fixed height assignments preserve separate vertical aggregation groups, with auxiliary supervision of initial BEV features using targets from the same 3D cells. A dual-scale BEV context module adds broader context from a coarser grid. On SemanticKITTI and MCD, HiPFuse achieves 63.7% and 62.5% mIoU at 14.2 and 22.4 FPS on Jetson AGX Orin, respectively, exceeding the 10 Hz scan rate. Separate training and evaluation show indoor applicability. Replacing only the baseline semantic front end with HiPFuse in fixed robotic systems reduces odometry absolute trajectory error RMSE by 10.6% on average across two outdoor sequences and increases accepted-loop recall by 8.7 percentage points on SemanticKITTI. Qualitative semantic maps show more continuous road labeling. Our code is available at https://github.com/haiyang2022/HiPFuse.
