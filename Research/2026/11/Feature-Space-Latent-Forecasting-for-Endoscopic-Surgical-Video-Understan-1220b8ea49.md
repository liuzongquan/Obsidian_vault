---
title: "Feature-Space Latent Forecasting for Endoscopic Surgical Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18750"
tags: ["手术视频", "特征空间预测", "VFM"]
---

# Feature-Space Latent Forecasting for Endoscopic Surgical Video Understanding

在冻结视觉基础模型的特征空间做掩码未来预测，手术视频阶段预判与工具多标签预测均优于像素空间基线。

[阅读原文](https://arxiv.org/abs/2611.18750)

## 内容

arXiv:2611.18750v1 Announce Type: new
Abstract: Surgical workflow assistance is inherently anticipatory: systems must reason about how procedures evolve, not just recognize the current frame. However, many prior approaches perform prediction in pixel space by synthesizing future frames, which primarily focuses on appearance fidelity rather than the semantic representations required for downstream reasoning. To address this limitation, we propose a feature-space semantic forecasting framework that models temporal dynamics directly within the representations of a frozen Vision Foundation Model (VFM). Specifically, we build a hierarchical target representation from multi-layer VFM features, replace future-frame feature tokens with learnable \texttt{[MASK]} tokens, and train a masked transformer to forecast the corresponding future latent features from observed context, thereby formulating procedural evolution as masked future feature prediction. Experiments on public laparoscopic benchmarks demonstrate consistent improvements in phase anticipation, multi-label tool presence prediction, and remaining-time estimation over RGB-based forecasting baselines, while enabling a plug-and-play representation interface for lightweight downstream heads.
