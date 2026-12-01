---
title: "HapTwin: Learning Articulated Object Dynamics from a Single Visuo-Haptic Hand Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41593"
tags: ["HapTwin", "触觉", "关节物体动力学"]
---

# HapTwin: Learning Articulated Object Dynamics from a Single Visuo-Haptic Hand Interaction

从单次视觉-触觉手交互重建含阻力规律的关节物体数字孪生，接触力RMSE降低2.9倍。

[阅读原文](https://arxiv.org/abs/2611.41593)

## 内容

arXiv:2611.41593v1 Announce Type: cross
Abstract: Digital twins must reproduce not only how articulated parts move, but also how they resist applied forces. Our goal is simple: reconstruct articulated twins that resist. Existing reconstruction and generation approaches typically assign dynamics from defaults or learned priors, while force-based identification often relies on robotic actuation and designed excitation. We present HapTwin, which reconstructs a force-grounded articulated twin from a single natural hand interaction recorded with RGB-D cameras and a fingertip force sensor. HapTwin combines measured forces, surface-constrained contact, and per-frame poses to learn an object-specific joint resistance law. Differentiable rollouts jointly match observed poses, images, and contact forces across frames, capturing resistance effects of friction, latches, and springs. Across nine interactions with four real objects, HapTwin reduces generalized contact-force RMSE by 2.9x on average over the strongest baseline. The resistance laws integrate seamlessly into standard robot simulators, and the twins generalize to a novel contact point, enabling force-aware planning beyond the demonstration. Project page: https://tt-232.github.io/HapTwin/
