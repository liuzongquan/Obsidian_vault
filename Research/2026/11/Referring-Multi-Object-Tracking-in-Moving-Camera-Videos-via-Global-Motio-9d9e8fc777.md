---
title: "Referring Multi-Object Tracking in Moving-Camera Videos via Global Motion Compensation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04185"
tags: ["RMOT", "全局运动补偿", "行车视角"]
---

# Referring Multi-Object Tracking in Moving-Camera Videos via Global Motion Compensation

在行车视角视频中估计相机运动并提取残差运动，作为插件与指代多目标跟踪结果做后期融合以提升匹配。

[阅读原文](https://arxiv.org/abs/2610.04185)

## 内容

arXiv:2610.04185v2 Announce Type: replace
Abstract: Referring multi-object tracking (RMOT) takes a video and a language expression as input and tracks all referred objects. Many tracking requirements involve how an object moves rather than how it appears. However, in a video captured by a moving camera, a parked vehicle may appear to move, while a moving vehicle may show little displacement. Existing RMOT methods relate motion with text but do not explicitly remove camera-induced motion. In this paper, we propose extracting residual motion across frames by estimating camera motion in driver-view videos and compare motion characteristics with the query expression. We consider the motion-matching extent and integrate it with the RMOT method's prediction result through late fusion. In the evaluation, we verify the performance gain of taking the motion compensation module as a plug-in across different RMOT hosts.
