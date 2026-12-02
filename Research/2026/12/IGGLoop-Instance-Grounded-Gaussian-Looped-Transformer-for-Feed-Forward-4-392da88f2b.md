---
title: "IGGLoop: Instance-Grounded Gaussian Looped Transformer for Feed-Forward 4D Driving Scene Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41178"
tags: ["4D重建", "驾驶场景", "高斯泼溅"]
---

# IGGLoop: Instance-Grounded Gaussian Looped Transformer for Feed-Forward 4D Driving Scene Reconstruction

提出IGGLoop实例级前馈4D驾驶场景重建，Waymo上PSNR提升2.57%且参数仅6.4%。

[阅读原文](https://arxiv.org/abs/2611.41178)

## 内容

arXiv:2611.41178v2 Announce Type: replace
Abstract: Reconstructing dynamic driving scenes for controllable re-simulation requires accurate reconstruction of individual traffic participants and their motion, together with the ability to manipulate them independently. Existing feed-forward approaches primarily target scene-level visual fidelity, while instance-level modeling and control often rely on auxiliary models or 3D annotations. Our key observation is that persistent instance associations allow complementary visual cues to be aggregated across frames for joint Gaussian reconstruction and motion estimation. Therefore, we present IGGLoop, an instance-grounded framework for feed-forward 4D driving scene reconstruction that unifies instance segmentation, tracking, Gaussian reconstruction, and motion estimation. Instance queries predict object masks and maintain identities across frames, enabling Gaussian and motion queries to aggregate complementary observations of each instance. A shared-weight Looped Transformer iteratively refines multi-frame geometric features for camera pose and depth estimation. Experiments on Waymo, nuScenes, and Argoverse 2 demonstrate competitive reconstruction quality, with a 2.57% PSNR gain over the state-of-the-art pose-free baseline on Waymo, only 6.4% of its parameters, and a 3.45x speedup. Using the predicted instance identities and motion, we further aggregate cross-frame observations and recover complete Gaussian assets while preserving their scene poses. These assets support independent instance insertion, removal, and repositioning for controllable re-simulation.
