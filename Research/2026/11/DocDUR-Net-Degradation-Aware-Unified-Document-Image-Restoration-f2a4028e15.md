---
title: "DocDUR-Net: Degradation-Aware Unified Document Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34860"
tags: ["DocDUR-Net", "文档修复", "退化感知"]
---

# DocDUR-Net: Degradation-Aware Unified Document Image Restoration

提出退化感知统一文档图像修复网络，无需外部任务选择即可自适应修复。

[阅读原文](https://arxiv.org/abs/2611.34860)

## 内容

arXiv:2611.34860v1 Announce Type: new
Abstract: Captured document images often suffer from diverse degradations caused by uncontrolled imaging conditions, which reduce readability and obscure fine text structures. Single-degradation restoration methods are usually trained and deployed for individual degradation types, and therefore require model selection before restoration. Unified restoration models alleviate the need to maintain multiple restoration networks by sharing one network across tasks, but representative unified document image restoration methods still depend on external task selection. This dependency limits automatic document image restoration. We propose DocDUR-Net, a degradation-aware unified restoration network that derives restoration guidance directly from the input image. It introduces a Degradation Perception Module (DPM) to extract degradation representations and predict degradation weights, and Degradation Prior-guided Adaptive Feature Fusion (DP-AFF) to combine learnable degradation priors with degradation features extracted from the input. The resulting guidance is injected into a shared restoration backbone, enabling adaptive restoration without external task selection. DocDUR-Net also supports a manual mode with explicit task selection. Experiments on document image restoration benchmarks show that DocDUR-Net achieves the best average PSNR of 29.405 dB and SSIM of 0.960 among unified methods while remaining competitive with single-degradation methods.
