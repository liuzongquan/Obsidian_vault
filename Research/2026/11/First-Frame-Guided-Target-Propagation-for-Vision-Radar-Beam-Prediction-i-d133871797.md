---
title: "First-Frame Guided Target Propagation for Vision-Radar Beam Prediction in Crowded V2I"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37802"
tags: ["波束预测", "V2I", "毫米波"]
---

# First-Frame Guided Target Propagation for Vision-Radar Beam Prediction in Crowded V2I

提出目标条件化的视觉-雷达波束预测框架，用首帧引导目标传播，Top-1准确率较场景级基线提升3.97%。

[阅读原文](https://arxiv.org/abs/2611.37802)

## 内容

arXiv:2611.37802v1 Announce Type: cross
Abstract: Beam prediction can reduce training overhead for millimeter-wave (mmWave) vehicle-to-infrastructure (V2I) links, but in crowded roadside scenes it is difficult to associate camera and radar evidence with the target vehicle. In this paper, we propose a target-conditioned vision-radar beam prediction framework. First, a first-frame guided target propagation scheme identifies the target vehicle once and propagates this association through the image sequence, including occluded frames. Then, a calibrated image-to-range mapping transfers the propagated box to the radar domain, where it selects local range-angle/range-velocity (RA/RV) windows of the same vehicle. The target masks and local RA/RV windows are fused by a multimodal network for beam prediction. Experiments on DeepSense 6G Scenario 31 show that the proposed propagation misses the target in 0.6% of the test frames and 5.3% of the occluded frames. Consequently, the framework improves distance-based accuracy (DBA) by 0.0358 and Top-1 accuracy by 3.97% over the scene-level baseline and outperforms three image-radar fusion networks.
