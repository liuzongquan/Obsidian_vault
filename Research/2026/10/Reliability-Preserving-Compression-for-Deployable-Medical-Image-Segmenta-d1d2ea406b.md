---
title: "Reliability-Preserving Compression for Deployable Medical Image Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25460"
tags: ["医学分割", "混合精度", "可靠性压缩"]
---

# Reliability-Preserving Compression for Deployable Medical Image Segmentation

SGAV-MP在可靠性约束下选层精度，实现3.59-7.82倍压缩且保Dice。

[阅读原文](https://arxiv.org/abs/2610.25460)

## 内容

arXiv:2610.25460v1 Announce Type: cross
Abstract: Post-training compression of pretrained medical segmentation models commonly uses quantization, pruning, or distillation to reduce model size and computational cost. Existing medical segmentation quantization studies mainly evaluate Dice, model size, memory, and latency, but this is incomplete for safety-critical use because compressed models should also preserve uncertainty signals that indicate unreliable predictions. We study this problem in compressed MRI/CT segmentation and formalize why Dice can remain stable while uncertainty changes. Motivated by this failure mode, we propose score-guided aggregate-validated mixed precision (SGAV-MP), a post-training compression framework that selects layer precisions under reliability constraints. SGAV-MP ranks quantization actions with a compact benefit-risk score and accepts them only after full-model reliability validation on a calibration set. Across five 2D backbones and three 3D benchmarks, SGAV-MP preserves FP32-level Dice and high uncertainty-map agreement, achieving $3.59\times$--$7.8\times$ compression in 2D and $4.73\times$--$7.82\times$ in 3D. We also report backend-supported TensorRT deployment measurements separately to distinguish runtime execution from reliability-preserving storage compression.
