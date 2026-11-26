---
title: "Guiding Visual Autoregressive Models through Spectrum Weakening"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.22991"
tags: ["视觉自回归", "频谱弱化", "无分类器引导"]
---

# Guiding Visual Autoregressive Models through Spectrum Weakening

提出免训练频谱弱化框架，为视觉自回归模型实现可控引导生成。

[阅读原文](https://arxiv.org/abs/2511.22991)

## 内容

arXiv:2511.22991v2 Announce Type: replace
Abstract: Classifier-free guidance (CFG) has become a widely adopted practice for enhancing generation quality and improving condition alignment. Recent studies have explored guidance mechanisms for unconditional generation, yet these approaches remain fundamentally tied to assumptions specific to diffusion models. In this work, we propose a spectrum weakening framework for visual autoregressive (AR) models. The method is training-free and condition-free, constructing a controllable weak model in the spectral domain without architectural modifications. Specifically, we selectively retain spectral components along the channel dimension of internal representations to weaken features without requiring a complete spatial layout. We further apply spectrum renormalization to maintain feature scales during generation. Comprehensive empirical and ablation studies confirm the effectiveness of our approach, including raster-scan, random-order, and scale-wise AR, spanning discrete and continuous modeling and covering class and text-condition scenarios, demonstrating high-quality unconditional generation and strong prompt alignment for conditional generation.
