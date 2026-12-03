---
title: "From Scan to Scale: Rethinking State-Space Models for Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03931"
tags: ["ScaleState", "状态空间模型", "ImageNet"]
---

# From Scan to Scale: Rethinking State-Space Models for Vision

ScaleState以尺度为递归轴的四叉树状态空间算子替代空间扫描，无注意力在ImageNet-1K达84.5% Top-1。

[阅读原文](https://arxiv.org/abs/2612.03931)

## 内容

arXiv:2612.03931v1 Announce Type: new
Abstract: Visual perception integrates local details into progressively broader spatial context, whereas vision state-space models (SSMs) typically propagate information along scan paths over the image plane. Such spatial scanning imposes an arbitrary traversal order and relies on fixed-capacity hidden states to integrate information across regions of different scales. We take a different approach: propagating information through scale rather than along spatial scan paths. We introduce ScaleState, a scan-free selective state-space operator that treats scale as the recurrence axis. ScaleState evolves regional hidden states along a quadtree, where each transition merges four child states into a parent using region-conditioned gates and incorporates a new observation at that scale. Information accumulated at finer scales is carried into coarser states, while the number of state slots increases with the size of the represented region. At each scale, patches read from their corresponding regional states, and the scale-wise readouts are accumulated to update the patch features. This hierarchical recurrence enables information to propagate across the image in logarithmic steps, without spatial scanning. As an attention-free token mixer, ScaleState-B achieves 84.5% Top-1 accuracy on ImageNet-1K ($224\times224$). In SiT-style flow models, replacing attention with ScaleState improves $\mathrm{FID}^{50k}$ for ImageNet-1K class-conditional generation ($256\times256$) across all three model sizes (S/2, B/2, and L/2) after 400K training iterations. Training ablations evaluate the gate and readout designs, while inference-time interventions demonstrate the importance of spatially aligned regional states and patch-specific readouts for context aggregation.
