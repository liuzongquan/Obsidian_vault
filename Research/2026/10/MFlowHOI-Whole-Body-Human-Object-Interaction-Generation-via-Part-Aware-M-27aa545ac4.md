---
title: "MFlowHOI: Whole-Body Human-Object Interaction Generation via Part-Aware MeanFlow"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16252"
tags: ["MFlowHOI", "人体物体交互", "MeanFlow"]
---

# MFlowHOI: Whole-Body Human-Object Interaction Generation via Part-Aware MeanFlow

提出MFlowHOI单步全身人-物交互生成框架，在运动质量与文本对齐上优于基线并大幅降推理时间。

[阅读原文](https://arxiv.org/abs/2610.16252)

## 内容

arXiv:2610.16252v1 Announce Type: new
Abstract: Whole-body human-object interaction (HOI) generation requires coordinating body and finger motion, object trajectories, and time-varying contacts. Existing methods typically rely on iterative diffusion or test-time optimization, resulting in high inference costs. Direct one-step generation is highly desired in downstream applications due to efficient inference. However, it is challenging because these HOI components differ substantially in structure and scale. We present MFlowHOI, an efficient one-step framework for whole-body HOI generation. A Contact-Aware Multipart RVQVAE organizes body, hand, object, and contact signals into a structured latent space, with a shared decoder preserving their global coordination. An ST-DiT then models temporal and cross-part dependencies in this space and generates a complete interaction in a single MeanFlow evaluation. Predicted object-local contact correspondences further enable geometric refinement and interaction-preserving transfer to photorealistic 3D Gaussian avatars with different body proportions. Experiments demonstrate that MFlowHOI outperforms existing base generators in motion quality and text alignment while substantially reducing inference time.
