---
title: "Efficient All-in-One Weather Restoration using Spectral Harmonization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02839"
tags: ["FReSH-IR", "天气复原", "频谱协调"]
---

# Efficient All-in-One Weather Restoration using Spectral Harmonization

提出轻量全天候图像复原方法FReSH-IR，用傅里叶跳连融合高低频特征，参数量和运算量比Transformer方法少80%。

[阅读原文](https://arxiv.org/abs/2609.02839)

## 内容

arXiv:2609.02839v3 Announce Type: replace
Abstract: Adverse weather conditions such as rain, haze, and snow significantly degrade image quality, posing challenges for both human perception and physical AI. Existing restoration methods require large computational budgets, struggling to process high-resolution images and handle different degradations. In this paper, we present Frequency Reconstruction via Spectral Harmonization, a novel lightweight all-in-one restoration method that explicitly decomposes feature representations into high- and low-frequency components at each scale of a hierarchical encoder-decoder architecture. By combining spectral decomposition with spatial processing through Fourier-based skip connections, FReSH-IR captures complementary frequency information without sacrificing spatial detail. Our approach achieves similar restoration quality with 80% fewer parameters and operations than transformer-based models. Extensive experiments demonstrate that our method offers a great efficiency-performance trade-off, highlighting its practical applications in constrained-resource systems. https://github.com/cidautai/FReSH-IR
