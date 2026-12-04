---
title: "Your 3D Tracker Can Do Better Without Retraining"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04828"
tags: ["3D点跟踪", "后处理优化", "TAP-Vid-3D"]
---

# Your 3D Tracker Can Do Better Without Retraining

TrackOpt通过逐场景后处理优化静态点一致性与刚体运动约束，无需重训即提升APD最多6.5点。

[阅读原文](https://arxiv.org/abs/2612.04828)

## 内容

arXiv:2612.04828v1 Announce Type: new
Abstract: 3D point tracking remains constrained by the scarcity of ground-truth annotations, limiting the generalization of learned trackers to real-world scenes. Recent advances have primarily addressed this limitation through improved tracking architectures and training strategies, yet depth drift and jitter often persist in real-world predictions. In this paper, we show that 3D point trackers can be improved without retraining through per-scene, post-hoc optimization. We identify two sources of geometric redundancy that constrain time-varying tracking errors: repeated observations of static points provide constraints on frame-dependent depth and camera-scale inconsistencies, while trajectories on the same moving object constrain its motion despite noisy individual depth estimates. Building on this insight, we introduce TrackOpt, which refines pretrained 3D tracks by aligning static observations in a shared world coordinate system and fitting coherent motion to groups of tracks belonging to the same moving object. Across diverse pretrained trackers, TrackOpt improves APD by up to 6.5 points on TAP-Vid-3D and 5.8 points on HOT3D through post-hoc refinement, without retraining. Our code will be publicly released upon acceptance.
