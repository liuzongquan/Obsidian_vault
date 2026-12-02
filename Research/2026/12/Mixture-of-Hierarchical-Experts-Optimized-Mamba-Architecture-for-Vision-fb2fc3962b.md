---
title: "Mixture-of-Hierarchical Experts: Optimized Mamba Architecture for Vision Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01271"
tags: ["MoH", "Mamba扩散", "FID"]
---

# Mixture-of-Hierarchical Experts: Optimized Mamba Architecture for Vision Diffusion

提出分层专家混合的Mamba扩散骨干MoH，CelebA-HQ上FID从14.27降至7.99，并降低算力与延迟。

[阅读原文](https://arxiv.org/abs/2612.01271)

## 内容

arXiv:2612.01271v1 Announce Type: cross
Abstract: Existing Mamba-based diffusion backbones primarily rely on sequential propagation, providing limited mechanisms for explicitly modeling spatial and multi-scale representations. We address this limitation by proposing Mixture-of-Hierarchical Experts (MoH), a Mamba-based diffusion backbone that introduces hierarchical Mamba scanning across multiple spatial resolutions. This hierarchy allows Mamba to capture complementary representations ranging from coarse global structure to fine-grained spatial details. However, the representations and computations required for denoising vary substantially across timesteps, making a fixed hierarchical computation suboptimal. Rather than using a fixed hierarchy, MoH organizes choices in representation scale, feature transformation, and Mamba propagation depth into a structured expert space. These choices are dynamically coordinated according to the denoising state, allowing both spatial representation and sequential processing to evolve throughout denoising. At comparable model scales, MoH substantially improves generation quality in both unconditional and text-conditional settings, reducing FID from 14.27 to 7.99 on CelebA-HQ $256\times256$ and from 41.80 to 20.00 on MS-COCO, while also reducing GFLOPs and inference latency. Code will be available at https://github.com/yejun2/Mixture-of-Hierarchical-Experts.
