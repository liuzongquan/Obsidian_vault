---
title: "Keeping Targets on Track: Evidence-Grounded Lightweight Infrared-Visible Video Fusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01933"
tags: ["TrajLite-Fuse", "红外可见光融合", "轨迹库"]
---

# Keeping Targets on Track: Evidence-Grounded Lightweight Infrared-Visible Video Fusion

提出因果式红外可见光视频融合框架TrajLite-Fuse，以持续目标轨迹作为融合控制信号。

[阅读原文](https://arxiv.org/abs/2612.01933)

## 内容

arXiv:2612.01933v1 Announce Type: new
Abstract: Infrared-visible video fusion aims to preserve recognizable target cues under changing illumination and partial occlusion. Yet, frame-level quality and scene-level temporal consistency are insufficient to ensure target continuity across frames. To address this gap, we propose TrajLite-Fuse, a causal framework that makes persistent target identity an explicit control signal for current-frame fusion. A motion-aligned scene branch produces a complete base frame, while a fixed-capacity trajectory bank maintains target geometry, identity, and lifecycle state for selective refinement. Within a shared refinement budget, selected active trajectories guide the mixing and transformation of current infrared, visible, and scene-enhanced features according to persistent identity. Lifecycle gates modulate the writeback weights of active trajectories, while normalized track-to-pixel composition combines their spatially supported residuals with the base frame through pixel-wise normalization. The resulting image integrates targeted corrections with complete scene coverage, and compact scene and trajectory states support streaming inference. Experiments on multiple datasets demonstrate improved fusion quality and temporal consistency. Gains in downstream tracking further highlight the value of identity-guided image formation in preserving recognizable target cues across frames. Code: https://github.com/fcsss/TrajLite-Fuse
