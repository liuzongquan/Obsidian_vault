---
title: "EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06320"
tags: ["EvEgoIMU", "事件相机", "惯性动捕"]
---

# EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture

提出融合头戴单目事件相机与稀疏IMU的第一人称全身动捕EvEgoIMU，EIHP-FastMotion上MPJPE较EventEgo3D++降8.4%，遮挡数据集上降49.9%。

[阅读原文](https://arxiv.org/abs/2612.06320)

## 内容

arXiv:2612.06320v1 Announce Type: new
Abstract: Egocentric 3D human motion capture is a fundamental and challenging problem. While RGB-based methods achieve high accuracy under favorable conditions, they degrade during fast movements, low-light conditions and severe occlusions. Alternative visual sensors like event cameras offer high temporal resolution and illumination robustness; however, visual-only modalities remain inherently vulnerable to occluded or out-of-frame body parts. Conversely, inertial measurement units (IMUs) provide motion cues independent of visibility but lack spatial visual context. To address these limitations, we propose EvEgoIMU for a sensing setting that combines a body-facing monocular event camera with sparse body-worn IMUs for egocentric 3D full-body pose estimation. To the best of our knowledge, this is the first human motion capture setting to combine event and IMU sensing for this task. Our fusion architecture processes event streams and IMU measurements through dedicated encoders, converting heterogeneous data into spatiotemporal tokens. Joint queries with temporal cross-attention then aggregate these complementary cues using joint and time-dependent weights. For evaluation, we construct two real-world event and IMU motion capture datasets: EIHP-FastMotion, focusing on highly dynamic actions, and EIHP-Visibility, targeting severe occlusions and challenging illumination. On EIHP-FastMotion, EvEgoIMU reduces MPJPE relative to EventEgo3D++ and E-3DPSM by 8.4% and 22.1%, respectively. On EIHP-Visibility, it achieves a 49.9% MPJPE reduction over GlobalPose, while outperforming event-only and IMU-only variants under severe occlusions. Our project page is available at https://wataru823.github.io/EvEgoIMU/.
