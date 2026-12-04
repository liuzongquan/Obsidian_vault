---
title: "TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04906"
tags: ["手部追踪", "电磁触觉融合", "自我中心"]
---

# TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing

TachinPose-VET融合立体视觉、腕部电磁与全手触觉信号，PA-MPJPE较视觉基线降27.47%。

[阅读原文](https://arxiv.org/abs/2612.04906)

## 内容

arXiv:2612.04906v1 Announce Type: new
Abstract: Egocentric (EGO) data play a critical role in training robot foundation models. High-quality egocentric data for embodied foundation models can be substantially more useful when paired with accurate hand pose and contact information; such information is currently acquired primarily using sensing gloves. However, sensing gloves alter the visual appearance of the hand, degrading the performance of hand trackers designed for bare hands and thereby reducing hand-tracking accuracy. We present TachinPose-VET, an egocentric 3D hand tracking framework that fuses stereo vision with wrist-local electromagnetic sensing (EMF) and full-hand tactile signals from TachinGlove\_Pro-E gloves under optical motion capture (MoCap) supervision. We evaluate four modality configurations on a dataset of 161 synchronized MoCap-supervised sessions using a session-disjoint split. Compared with the EgoHand-based stereo visual baseline, the full model reduces Procrustes-aligned mean per-joint position error (PA-MPJPE) by 27.47%, wrist-relative MPJPE (Rel-MPJPE) by 14.04%, and camera-space absolute MPJPE (Abs-MPJPE) by 4.63%. EMF observations account for most of the articulation improvement, while tactile signals provide additional gains when fused with EMF.
