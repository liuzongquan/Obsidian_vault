---
title: "QuoRem: One Quotient-Remainder Parent for Temporal Precision Switching in Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36084"
tags: ["QuoRem", "DiT量化", "W4A4"]
---

# QuoRem: One Quotient-Remainder Parent for Temporal Precision Switching in Diffusion Transformers

QuoRem用商余分解单检查点切换W8A8与W4A4，最高达BF16的2.18倍加速并省半显存。

[阅读原文](https://arxiv.org/abs/2611.36084)

## 内容

arXiv:2611.36084v1 Announce Type: new
Abstract: Diffusion transformers (DiTs) process thousands of image tokens per step, so speedup requires quantizing both weights and activations for integer Tensor Cores. Static W8A8 caps speedup, while static W4A4 degrades layout and detail. Switching between W8A8 and W4A4 across steps combines 8-bit fidelity with 4-bit speed, yet existing methods hold two separate models in memory, shift 4-bit weights negative via naive bit-slicing, leave token-shared activation shifts uncentered, or use rigid one-way schedules. We present QuoRem, a single-parent framework that runs W8A8 and adapter-free W4A4 from one checkpoint at 1.00 byte per weight (B/w). Offline, an offset quotient-remainder decomposition splits each 8-bit weight losslessly into a nearly unbiased 4-bit quotient plane ($\mathbf{Q}$) and a 4-bit remainder plane ($\mathbf{R}$). Online, 4-bit steps subtract the shared token mean before quantization and restore it via one vector-matrix product across $(\mathbf{Q}, \mathbf{R})$ without low-rank branches. Along the trajectory, a one-pass Waterline profiler models early layout drift and late detail loss to unify one-switch and multi-phase schedules, while PlaneFold folds weight planes in place only at switches with negligible overhead. Across four DiT backbones, QuoRem halves the GPU memory of dual-checkpoint baselines, reaches up to $2.18\times$ speedup over BF16 with half the steps in 4-bit, and sets the best Pareto frontier of speed and fidelity.
