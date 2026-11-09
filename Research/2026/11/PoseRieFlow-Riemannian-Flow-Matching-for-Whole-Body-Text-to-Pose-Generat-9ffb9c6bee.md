---
title: "PoseRieFlow: Riemannian Flow Matching for Whole-Body Text-to-Pose Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09692"
tags: ["PoseRieFlow", "黎曼流匹配", "全身姿态生成"]
---

# PoseRieFlow: Riemannian Flow Matching for Whole-Body Text-to-Pose Generation

在SMPL-H旋转乘积流形上做流匹配，仅2160万参数实现含手部关节的文本到全身姿态生成。

[阅读原文](https://arxiv.org/abs/2611.09692)

## 内容

arXiv:2611.09692v1 Announce Type: new
Abstract: We present PoseRieFlow, a compact flow-matching framework for text-conditioned generation of whole-body 3D human poses. Prior text-to-pose methods either neglect articulated hands or model rotations in Euclidean space despite their non-Euclidean geometry. PoseRieFlow instead formulates generation directly on the product manifold of SMPL-H joint rotations, learning a text-conditioned vector field that transports samples from an isotropic $\mathrm{SO}(3)$ Gaussian prior to the data distribution along Riemannian geodesics. A part-tokenized Diffusion Transformer aggregates the 52 joints into eight body-part tokens, allocating a dedicated token and nonlinear projector to each hand, and restores per-joint resolution through part-specific decoders, shortening the sequence while improving kinematic fidelity over per-joint tokenization. With only 21.6M trainable parameters, PoseRieFlow supports expressive SMPL-H generation with detailed hand articulation at a fraction of the scale of recent LLM-based generators. On PoseScript, it attains the lowest whole-body kinematic error among all hand-producing methods, with consistent kinematic gains from the Riemannian formulation over its Euclidean counterpart at every practical inference budget, while distributional and retrieval metrics remain comparable between them.
