---
title: "NOVA: Normalization-Aware Output-Guided Attention Acceleration for Video Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28115"
tags: ["NOVA", "稀疏注意力", "视频扩散"]
---

# NOVA: Normalization-Aware Output-Guided Attention Acceleration for Video Diffusion Transformers

提出归一化感知输出引导稀疏注意力，vDiT上PSNR最高提升1.55dB并提速1.82倍。

[阅读原文](https://arxiv.org/abs/2611.28115)

## 内容

arXiv:2611.28115v1 Announce Type: new
Abstract: Video diffusion transformers (vDiTs) have become the main backbone for video generation. The quadratic cost of self-attention limits their efficiency at high resolutions and long durations. Existing sparse attention methods often rely on preserving high attention weights. However, these criteria do not fully capture the fidelity of the final value-weighted output, whose error depends jointly on changes to the attention numerator and the softmax denominator.
We propose NOVA, a coarse-to-fine sparse attention framework that first approximates the full normalized output using size-weighted key/value centroids. Building on this estimate, we construct a residual proxy that accounts for coupled numerator-denominator errors by centering value contributions around the estimated output. This proxy guides the selection of query-key blocks for refinement under a predefined block budget for each query cluster. Selected blocks are evaluated through exact token-level computation, while the remaining blocks contribute through their centroids under a shared softmax normalization. On five vDiTs, NOVA achieves the best PSNR, SSIM, and LPIPS among sparse attention methods, improving PSNR by up to 1.55\,dB over the strongest baseline, while delivering up to 1.82$\times$ end-to-end speedup on an H100 GPU.
