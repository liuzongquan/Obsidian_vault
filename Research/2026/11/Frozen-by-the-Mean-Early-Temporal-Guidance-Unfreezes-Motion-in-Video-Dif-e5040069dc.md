---
title: "Frozen by the Mean: Early Temporal Guidance Unfreezes Motion in Video Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28762"
tags: ["THAW", "视频扩散", "CFG时序引导"]
---

# Frozen by the Mean: Early Temporal Guidance Unfreezes Motion in Video Diffusion Models

提出免训练方法THAW，在去噪初期对CFG差分加分离权重的残差引导，VBench动态程度提升约14-15点。

[阅读原文](https://arxiv.org/abs/2611.28762)

## 内容

arXiv:2611.28762v1 Announce Type: new
Abstract: Video diffusion models can render convincing frames while failing to produce the requested action. Increasing classifier-free guidance (CFG) can strengthen motion, but also saturates and shifts colors. Scalar CFG assigns the same coefficient to the averaged and frame-varying components of its prediction difference, limiting independent control of temporal variation. THAW, Temporal Harmonic Amplification during Warm-up, retains stock CFG and adds a separately weighted residual during an initial denoising window. Its dose specifies the added norm relative to the current CFG difference, giving the extra guidance a consistent relative budget across sampling steps. THAW is training-free and reuses CFG's two model predictions with an unchanged network evaluation count. It improves cost-matched motion over scalar and scheduled CFG on five video models, with positive point estimates against existing guidance methods on three of them. On VBench, THAW raises dynamic degree by about 14 to 15 points over stock CFG while increasing total scores on a different set of three models.
