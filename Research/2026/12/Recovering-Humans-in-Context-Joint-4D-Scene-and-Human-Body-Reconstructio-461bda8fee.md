---
title: "Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02040"
tags: ["4D人体重建", "SMPL-X", "单目视频"]
---

# Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video

提出在线统一框架，从单目视频联合恢复全局SMPL-X人体、相机轨迹与稠密场景点云。

[阅读原文](https://arxiv.org/abs/2612.02040)

## 内容

arXiv:2612.02040v1 Announce Type: new
Abstract: Accurately recovering human motion in the context of a 3D environment is fundamental to creating realistic digital twins, immersive AR/VR experiences, and context-aware robotics. However, humans do not move in isolation; their trajectories and poses are grounded by the physical constraints and geometry of the surrounding world. In this work, we leverage this observation and present an online unified framework for 4D human-scene reconstruction that jointly recovers global SMPL-X bodies, camera trajectories, and dense scene point clouds in a consistent world coordinate space. We formulate the task as the refinement of a dense 4D tracking backbone, repurposing the rich spatiotemporal representations of a pre-trained video model to guide geometric recovery. Our method operates in a sliding-window fashion with fixed per-window latency: within each window, test-time post-processing uses detected humans as metric anchors to resolve the scale ambiguity of monocular depth, while cross-window stitching enforces temporal consistency across the full sequence. This design combines the stability of optimization-based methods with the efficiency of an online system. Extensive evaluations on multiple datasets demonstrate that our model achieves state-of-the-art accuracy and superior temporal stability, highlighting the importance of dense spatiotemporal priors for high-fidelity human-scene understanding.
