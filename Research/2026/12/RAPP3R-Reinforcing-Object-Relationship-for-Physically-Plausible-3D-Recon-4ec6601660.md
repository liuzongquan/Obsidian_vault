---
title: "RAPP3R: Reinforcing Object Relationship for Physically Plausible 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40500"
tags: ["RAPP3R", "物理合理重建", "GDPO"]
---

# RAPP3R: Reinforcing Object Relationship for Physically Plausible 3D Reconstruction

提出RAPP3R，用门控物体间注意力和体积RoPE结合GDPO，提升单图多物体3D重建物理合理性。

[阅读原文](https://arxiv.org/abs/2611.40500)

## 内容

arXiv:2611.40500v1 Announce Type: new
Abstract: We present RAPP3R, a unified framework that combines architectural enhancements with a reinforcement learning strategy for physically plausible multi-object 3D scene reconstruction from a single image. Building on a pre-trained joint shape-pose generator that processes each object independently, RAPP3R equips the model to reason about interactions across the objects. Gated Inter-Object Attention introduces an inter-object branch while preserving the pre-trained model's behavior at initialization. Volume-RoPE further encodes each object's position and spatial extent, providing explicit spatial context for attention across objects. Building on these architectural changes, we train the model with GDPO to learn physical relationships in a scene, such as collisions and floating. We overcome the limitations of scene-level reinforcement learning through object-wise advantage computation. As a result, our experiments show that RAPP3R outperforms prior methods in both pose accuracy and physical plausibility.
