---
title: "RASteer: Retain-Aware Activation Steering for Concept Erasure in Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.01969"
tags: ["RASteer", "概念擦除", "激活引导"]
---

# RASteer: Retain-Aware Activation Steering for Concept Erasure in Diffusion Models

提出免训练保留感知激活引导RASteer，构建保留子空间并自适应校准擦除方向，在扩散模型概念擦除中更好平衡擦除与保留。

[阅读原文](https://arxiv.org/abs/2610.01969)

## 内容

arXiv:2610.01969v2 Announce Type: replace
Abstract: Concept erasure removes a target concept, such as a copyrighted style, a recognizable character, or unsafe content, from a pretrained text-to-image diffusion model while preserving other content. Existing activation steering methods derive the erasure direction from the target alone. Yet target and retained concepts often overlap in representation space, so steering along this direction also suppresses retained concepts. We propose Retain-aware Activation Steering (RASteer), a training-free method that builds a retain subspace from the concepts to preserve. Its Retain-Orthogonal Steering module, ROS, removes the components of the erasure direction that align with this subspace. Because full removal can weaken erasure, its Overlap-Adaptive Calibration module, OAC, uses the measured overlap to set how much of these components to remove at each layer and denoising step. Experiments on unsafe-content, instance, and artistic-style erasure across multiple backbones show that RASteer matches or outperforms activation steering and weight editing baselines and better balances erasure and preservation.
