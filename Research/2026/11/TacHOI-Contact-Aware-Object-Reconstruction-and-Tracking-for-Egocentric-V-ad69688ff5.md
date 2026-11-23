---
title: "TacHOI: Contact-Aware Object Reconstruction and Tracking for Egocentric Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26764"
tags: ["TacHOI", "触觉融合", "手物重建"]
---

# TacHOI: Contact-Aware Object Reconstruction and Tracking for Egocentric Videos

提出免训练TacHOI，用触觉接触约束单目第一人称视频中的物体深度与尺度，ARCTIC误差由15.6cm降至3.6cm。

[阅读原文](https://arxiv.org/abs/2611.26764)

## 内容

arXiv:2611.26764v1 Announce Type: cross
Abstract: Egocentric videos offer a scalable source of human demonstrations for robot learning. However, recovering metric object geometry and motion from monocular video is hindered by scale-depth ambiguity and hand-induced occlusion, while image-derived contact and shape priors alone cannot uniquely determine metric scale. We introduce TacHOI, a training-free framework that integrates tactile contact with monocular vision for joint hand-object reconstruction and tracking, without requiring object templates or depth sensors. Starting from pretrained visual estimates, TacHOI uses tactile contact to constrain object depth relative to the estimated hand, while spatially separated contacts on a metrically calibrated hand provide a physical ruler for object extent. It incorporates these constraints into a joint optimization of hand poses, object trajectories, and anisotropic object scale alongside visual alignment. Across 100 ARCTIC and HO3D sequences with synthesized tactile observations, TacHOI achieves the lowest median ADD-S\* among the evaluated baselines, reducing error from 15.6 to 3.6 cm on ARCTIC and achieving 2.8 cm on HO3D. Additional experiments on OpenTouch demonstrate its applicability to measured tactile observations.
