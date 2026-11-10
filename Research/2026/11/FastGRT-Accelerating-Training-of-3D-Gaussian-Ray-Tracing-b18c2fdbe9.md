---
title: "FastGRT: Accelerating Training of 3D Gaussian Ray Tracing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11586"
tags: ["FastGRT", "高斯光线追踪", "Vulkan"]
---

# FastGRT: Accelerating Training of 3D Gaussian Ray Tracing

提出Vulkan实现的FastGRT，解耦光线遍历与混合并复用前向计算，训练提速1.9至4.97倍。

[阅读原文](https://arxiv.org/abs/2611.11586)

## 内容

arXiv:2611.11586v1 Announce Type: new
Abstract: Ray Tracing enables rendering capabilities that are difficult to achieve with rasterization-based approaches such as 3D Gaussian Splatting (3DGS). However, the training cost of Gaussian-based ray tracing (GRT) is much higher than that of 3DGS. In this paper, we study how ray tracing using Gaussians executes on GPUs and show that a considerable fraction of the training cost arises from how the computation is organized. We develop FastGRT, which decouples ray traversal from blending and reuses work done in the forward pass for the backward pass. FastGRT further incorporates optimizations such as fast gradient accumulation and a hybrid BVH update strategy to tackle other major bottlenecks in the training pipeline. We implement FastGRT in Vulkan. To the best of our knowledge, it is the first Vulkan-based GRT implementation that supports both training and rendering. Compared to 3DGRT, FastGRT improves training time by 1.9$\times$ to 4.97$\times$, while preserving the original rendering formulation. Our code is open source.
