---
title: "ActListen: Acoustic World Models for 3D LiDAR Sound-Source Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38645"
tags: ["ActListen", "声源分割", "LiDAR"]
---

# ActListen: Acoustic World Models for 3D LiDAR Sound-Source Segmentation

发布首个音频提示LiDAR分割基准AudLiSeg，并提出声学世界模型闭环选位分割，室内mIoU 45.46%。

[阅读原文](https://arxiv.org/abs/2611.38645)

## 内容

arXiv:2611.38645v1 Announce Type: new
Abstract: Sound source grounding connects acoustic observations to the physical objects producing them. LiDAR provides precise 3D geometry, wide spatial coverage, and illumination-independent sensing, yet its potential for sound source grounding remains largely unexplored. To address this gap, we introduce AudLiSeg, the first benchmark for audio-prompted LiDAR segmentation, comprising 4,800 indoor observations across 52 HM3D scenes and 1,700 outdoor observations on KITTI/SemanticKITTI, with four-channel spatial audio, multi-pose sensing, and point-level active-source annotations. Consequently, we propose ActListen, an active framework for identifying and segmenting sounding objects without RGB input. At its core, ActListen employs Acoustic Hypothesis Grounding module to construct candidate object masks, emission hypotheses, and initial acoustic states. Building on these hypotheses, Closed-Loop Predictive Listening leverages a geometry-conditioned acoustic world model that combines physical sound propagation with learned representations to predict acoustic observations, select informative listening positions, and update source beliefs from acquired recordings. The final segmentation is produced on the original LiDAR point cloud without additional scans. We evaluate ActListen on AudLiSeg against adapted sound source localization and multimodal grounding baselines. Using five listening positions, ActListen achieves an average mIoU of 45.46% on the unseen AudLiSeg-Indoor test set, corresponding to a 9.75% relative improvement over random pose selection. On the Outdoor set, ActListen achieves 31.76% mIoU. The project page is available at https://empactlab.github.io/ActListen/.
