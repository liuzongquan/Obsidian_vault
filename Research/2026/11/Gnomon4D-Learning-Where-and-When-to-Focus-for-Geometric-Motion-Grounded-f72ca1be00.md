---
title: "Gnomon4D: Learning Where and When to Focus for Geometric Motion-Grounded World-Action Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02474"
tags: ["Gnomon4D", "世界动作模型", "4D几何场"]
---

# Gnomon4D: Learning Where and When to Focus for Geometric Motion-Grounded World-Action Modeling

提出联合预测未来视频、机器人动作与4D几何运动场的世界动作模型，在RoboTwin 2.0等基准领先。

[阅读原文](https://arxiv.org/abs/2611.02474)

## 内容

arXiv:2611.02474v1 Announce Type: new
Abstract: World-action models (WAMs) use video-generation priors to jointly predict future observations and robot actions. Yet RGB futures entangle physical state changes with appearance, while frame-wise depth and point maps lack temporal correspondence. Existing 4D approaches either keep motion implicit in visual features or translate predicted traces into actions through a separate interface. We present Gnomon4D, a WAM that jointly generates future video, robot actions, and GeoDelta, a video-aligned 4D geometric motion field encoding the cross-frame image-plane displacement and depth change of embodiment and object points. By placing embodiment motion and object responses in a shared space, GeoDelta exposes their motion relations to the action expert at inference. Interaction-Salient Attention (InSAttn) uses these relations to focus spatial readout on task-relevant interaction regions, while Transition-Anchored Aggregation (TransAgg) aggregates evidence around changes in their relative motion, such as grasp and release. GeoDelta describes surface motion independently of embodiment-specific controls, providing a shared human--robot quasi-action for action-free pretraining on EgoManip-5000H followed by robot mid-training on Robot-30H. Gnomon4D leads on RoboTwin~2.0, VLABench, and RoboDojo, and outperforms the strongest real-robot baseline by 7.0 and 16.0 percentage points under in-distribution and out-of-distribution settings, respectively.
