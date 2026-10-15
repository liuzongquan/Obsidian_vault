---
title: "Train to Stitch: Topology-Preserving Regularization for Interoperable Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19401"
tags: ["拓扑正则", "自编码器", "表示兼容"]
---

# Train to Stitch: Topology-Preserving Regularization for Interoperable Representations

提出用拓扑正则化对齐两个独立训练自编码器的潜在空间，无需训练期协调即可实现近似几何兼容，缩小互操作差距。

[阅读原文](https://arxiv.org/abs/2610.19401)

## 内容

arXiv:2610.19401v1 Announce Type: cross
Abstract: As large, powerful pre-trained models become more prevalent, there is growing interest in developing methods that allow different neural networks to be seamlessly combined with little or no direct communication between them. Take autoencoder-based data compression as an example: the ability to independently choose architectures and train encoder and decoder models, while still ensuring they work together, could fundamentally transform how such models are built, deployed, and updated. In this work, we introduce a novel approach that leverages topological regularization to align the latent spaces of two independently trained autoencoder models, entirely eliminating the need for coordination during training. We provide a conditional theoretical analysis showing how the structural agreement encouraged by our regularizer can translate into approximate geometric compatibility between independently learned representations. Reconstruction experiments validate this approach empirically, substantially narrowing the interoperability gap across multiple datasets.
