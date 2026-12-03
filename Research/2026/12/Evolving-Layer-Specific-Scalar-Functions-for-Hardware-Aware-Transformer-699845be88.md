---
title: "Evolving Layer-Specific Scalar Functions for Hardware-Aware Transformer Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14047"
tags: ["遗传编程", "层归一化", "ViT边缘部署"]
---

# Evolving Layer-Specific Scalar Functions for Hardware-Aware Transformer Adaptation

提出用遗传编程从预训练激活中演化层特定标量函数替代归一化，无需从头重训，在ViT等架构保持接近基线精度并减少边缘硬件计算周期。

[阅读原文](https://arxiv.org/abs/2605.14047)

## 内容

arXiv:2605.14047v4 Announce Type: replace
Abstract: Vision Transformers (ViTs) achieve state-of-the-art performance on challenging vision tasks, but their deployment on edge devices is hindered by the computational complexity and global reduction bottleneck imposed by layer normalization. Recent methods attempt to bypass this by replacing normalization layers with hardware-friendly scalar approximations. However, these homogeneous replacements do not optimally fit to all layers' behaviour and rely on expensive model retraining. In this work, we propose a highly efficient, hardware-aware framework that utilizes genetic programming (GP) to evolve heterogeneous, layer-specific scalar functions directly from pre-trained network activations. Because each layer receives its own expression, the evolved functions adapt to the changing normalization behaviour across network depth. Coupled with a novel post-training re-alignment strategy, our approach eliminates the need to retrain models from scratch entirely. After only 20 epochs of re-alignment, our modified models recover $84.32\%$ Top-1 ImageNet-1K accuracy on ViT-B and $85.74\%$ on ViT-L. Across four pre-trained architectures (ViT-B, ViT-L, Swin-B, and ConvNeXt-B), our best variant stays within $0.8\%$ of the pre-trained model, and our expressions outperform the homogeneous Dynamic Tanh (DyT) baseline in 11 of 12 settings. By retaining near-baseline accuracy while removing the global reduction bottleneck, our expressions make normalization cheaper on edge hardware. In register-transfer level (RTL) simulations of two chips, they need about three times fewer compute cycles than LayerNorm and half of its off-chip reads on edge devices with small on-chip memory.
