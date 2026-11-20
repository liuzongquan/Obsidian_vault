---
title: "D3-Cache: Accelerating Diffusion Models with Dynamic Mode Decomposition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25689"
tags: ["D3-Cache", "扩散加速", "动态模态分解"]
---

# D3-Cache: Accelerating Diffusion Models with Dynamic Mode Decomposition

提出D3-Cache用动态模态分解预测采样速度，免训练免标定，四个图像视频模型加速2.6-3.8倍。

[阅读原文](https://arxiv.org/abs/2611.25689)

## 内容

arXiv:2611.25689v1 Announce Type: new
Abstract: Diffusion Transformers generate high-quality images and videos, but every sampling step requires a full network evaluation. Training-free caching reduces this cost by reusing or forecasting network outputs across steps, but common approaches use per-model calibrated skip criteria or maintain per-layer prediction histories. We present D3-Cache, which applies Dynamic Mode Decomposition (DMD) to Diffusion sampling: it fits DMD to a short history of exact velocities and forecasts only the velocity that the scheduler consumes. A horizon-aware gate decides when to skip: whenever the network is evaluated, its output is compared with the forecast for that step, and the larger the error, the sooner the network is evaluated again, up to a cap on consecutive skipped steps. D3-Cache requires no training or per-model offline calibration curve and adds negligible memory. It shares one history length and risk tolerance across the four evaluated models. On four state-of-the-art image and video models, D3-Cache achieves speedups of 2.6-3.8x with high fidelity to the base model output.
