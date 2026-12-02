---
title: "One 4RROW, Every Target: Unified 4D Reconstruction and Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01686"
tags: ["4RROW", "4D重建", "视频实例分割"]
---

# One 4RROW, Every Target: Unified 4D Reconstruction and Recognition

提出统一模型4RROW，从单目视频联合完成4D重建、3D点跟踪与视频实例分割。

[阅读原文](https://arxiv.org/abs/2612.01686)

## 内容

arXiv:2612.01686v1 Announce Type: new
Abstract: Feedforward models have recently advanced 4D geometric reconstruction from dynamic video, while separate lines of work incorporate semantics into static 3D scenes. However, unifying dynamic geometry, tracking, and object recognition in a single feedforward network remains unaddressed. We introduce 4RROW, a unified model that jointly performs 4D reconstruction, 3D point tracking, and video instance segmentation from a single monocular video. By tightly coupling dense point trajectories with sequence-level instance masks across variable frame counts, 4RROW isolates dynamic objects and aggregates their visible observations over time into dense, multi-view 3D reconstructions frozen at any chosen timestamp. On joint geometry and instance recognition, 4RROW establishes a dynamic benchmark on the Waymo Open dataset, more than doubling the performance of a prior joint architecture, while also improving 3D mIoU on static ScanNet++. Furthermore, our single unified model improves upon prior state-of-the-art 3D point tracking (TAPVid-3D) while maintaining competitive 4D reconstruction and rivaling specialized 2D video instance segmentation systems across OVIS and YouTube-VIS.
