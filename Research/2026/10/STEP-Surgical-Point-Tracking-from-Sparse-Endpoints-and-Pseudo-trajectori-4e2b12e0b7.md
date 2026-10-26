---
title: "STEP: Surgical Point Tracking from Sparse Endpoints and Pseudo-trajectories"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31951"
tags: ["STEP", "手术点跟踪", "伪轨迹"]
---

# STEP: Surgical Point Tracking from Sparse Endpoints and Pseudo-trajectories

STEP用稀疏端点与伪轨迹两阶段训练手术点跟踪，诊断集端点误差由31.52降至16.80像素。

[阅读原文](https://arxiv.org/abs/2610.31951)

## 内容

arXiv:2610.31951v1 Announce Type: new
Abstract: Surgical point tracking requires persistent correspondence through tissue deformation and occlusion, yet dense trajectory annotations are costly to obtain. We present STEP, a two-stage framework that learns from surgical video and sparse physical endpoints. First, a frozen offline teacher generates candidate trajectories, and temporal reversibility and stereo consistency select dense supervision for a causal student. Second, a robust physical endpoint loss anchors terminal correspondence, while a round-trip loss constrains temporal consistency. A gradient-free prefix exposes training to accumulated drift, while a final differentiable window bounds activation memory. The trained tracker processes a single RGB stream with fixed weights. In STIR-to-VL-SurgPT transfer, temporal-stereo union selection reduces endpoint error by 7.0% relative to unfiltered trajectories. On a post-hoc diagnostic of 29 VL-SurgPT clips excluded from the endpoint-training manifest, STEP reduces endpoint error from 31.52 to 16.80 pixels relative to dense-label fine-tuning. These results support combining curated trajectories with physical observations to train surgical point trackers.
