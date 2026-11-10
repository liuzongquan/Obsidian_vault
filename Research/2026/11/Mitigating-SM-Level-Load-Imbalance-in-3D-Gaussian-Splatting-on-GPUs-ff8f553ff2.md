---
title: "Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12319"
tags: ["3DGS", "GPU调度", "负载均衡"]
---

# Mitigating SM-Level Load Imbalance in 3D Gaussian Splatting on GPUs

识别3D高斯泼溅GPU渲染的SM级负载不均衡，提出持久内核与分块调度，alpha混合最高加速5.6倍。

[阅读原文](https://arxiv.org/abs/2611.12319)

## 内容

arXiv:2611.12319v1 Announce Type: cross
Abstract: 3D Gaussian Splatting (3DGS) enables photorealistic, real-time rendering on commodity GPUs and is increasingly adopted in generative world models and autonomous driving simulators. However, existing optimizations rely on algorithmic changes that often require retraining, or on specialized accelerators that lack flexibility across evolving 3DGS variants. In this paper, we identify a fundamental inefficiency in GPU-based 3DGS rendering: severe SM-level load imbalance caused by uneven workloads across screen tiles. This imbalance creates a long execution tail, leaving most SMs idle while a few process computationally intensive tiles, particularly in large-scale urban scenes. To address this, we present a software-defined GPU scheduling approach that mitigates the execution tail. Our approach uses a persistent kernel to schedule heavy tiles first and selectively chunks outlier tiles across multiple CTAs. A lightweight per-frame policy determines when and how much to chunk using tile statistics already available in the rendering pipeline. Our approach requires neither retraining nor specialized hardware and can be applied orthogonally to existing optimizations across diverse 3DGS variants. Averaged per scene, it accelerates alpha blending by up to 2.93x on a large-scale urban scene, and by up to 5.6x on its most imbalanced frames, while retaining the original alpha blending formulation.
