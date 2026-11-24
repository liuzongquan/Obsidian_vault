---
title: "Dynamic Spectrum Re-parameterized Convolution for Cost-free Image Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28736"
tags: ["DSRC", "重参数化卷积", "图像增强"]
---

# Dynamic Spectrum Re-parameterized Convolution for Cost-free Image Enhancement

提出可插拔的频谱重参数化卷积DSRC，训练时学习频带调制、推理时解析融合为标准卷积，无额外推理开销。

[阅读原文](https://arxiv.org/abs/2611.28736)

## 内容

arXiv:2611.28736v1 Announce Type: new
Abstract: Image enhancement spans degradations with distinct spectral characteristics. Standard convolutions use fixed kernels, whereas dynamic convolutions gain adaptability at additional inference cost. We propose Dynamic Spectrum Re-parameterized Convolution (DSRC), a plug-and-play module that learns task-adaptive spectral responses during training while retaining standard convolution at inference. DSRC decomposes convolution kernels into frequency bands, applies learnable high/low-pass modulation, and incorporates lightweight residual branches. Owing to the linearity of these operations, all training-time components are analytically fused into a single kernel for inference. Experiments on low-light enhancement, underwater enhancement, and image super-resolution show consistent PSNR gains and generally improved or preserved SSIM and LPIPS across twelve backbone-task configurations, with unchanged deployed parameter counts and theoretical FLOPs, and no additional inference operators.
