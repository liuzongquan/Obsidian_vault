---
title: "Semantic Token Ordering for Faithful Video Diffusion Acceleration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05158"
tags: ["视频扩散加速", "稀疏注意力", "语义排序"]
---

# Semantic Token Ordering for Faithful Video Diffusion Acceleration

SemCurve沿1D语义曲线重排query与key以适配分页注意力，720p HunyuanVideo上PSNR提升0.48–1.76dB。

[阅读原文](https://arxiv.org/abs/2612.05158)

## 内容

arXiv:2612.05158v1 Announce Type: new
Abstract: Training-free sparse attention accelerates video diffusion, but position-based blocks ignore visual content, while feature clusters either fit GPU tiles poorly or split coherent regions. We introduce SemCurve, which decouples semantic grouping from execution by ordering post-RoPE queries and keys along 1D semantic curves. Minimum-spanning-tree traversal and within-cluster seriation keep fixed-size blocks and pages coherent across cluster boundaries for unmodified paged attention kernels. A key-variance correction improves skipped-page compensation, and error-aware routing reserves budget for poorly compensated pages. Under classifier-free guidance (CFG), our coherent routing strategy shares pass-averaged semantic curves and unites per-pass page selections. This mitigates error amplification without dropping pass-specific pages. On 720p HunyuanVideo and Wan2.2, SemCurve improves PSNR against the dense video by 0.48--1.76dB over the strongest baseline, at equal or higher speed than clustering baselines, and reaches 36.90dB at a 1.69x speedup on HunyuanVideo.
