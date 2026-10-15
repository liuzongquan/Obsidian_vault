---
title: "OmniPoser: Flexible Human Motion Recovery in the Wild with Masked Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19857"
tags: ["OmniPoser", "动作恢复", "流匹配"]
---

# OmniPoser: Flexible Human Motion Recovery in the Wild with Masked Flow Matching

提出通用人体动作恢复框架OmniPoser，用跨模态掩码与条件流匹配支持多种传感器输入，单步推理超700FPS。

[阅读原文](https://arxiv.org/abs/2610.19857)

## 内容

arXiv:2610.19857v1 Announce Type: new
Abstract: Recovering 3D human motion from sparse wearable sensors is challenging due to the inherent noise, occlusion, and instability of real-world tracking signals. Existing approaches are restricted to fixed sensor configurations and, when built on diffusion models, are computationally prohibitive for real-time deployment. We propose OmniPoser, a universal framework that recovers full-body SMPL motion from a flexible combination of heterogeneous inputs, such as 3D keypoints, sparse IMU rotations, head-mounted 6-DoF poses, or any subset thereof, within a single model. OmniPoser introduces a cross-modal masking mechanism paired with a Masked Conditioning Encoder, enabling one architecture to incorporate diverse sensor configurations through a masked design. A decoupled dual-stream generative backbone generates complete motion via Conditional Flow Matching, requiring only a single ODE integration step at inference. Across three settings and seven benchmarks, including in-the-wild Nymeria and Ego-Exo4D datasets, OmniPoser performs on par with state-of-the-art methods while running at over 700 FPS. The project page is available at https://jamesbridgewater51.github.io/omniposer-eccv/.
