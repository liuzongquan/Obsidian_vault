---
title: "FG-DSA: Frequency-Guided Depthwise Separable Attention for Efficient Dense Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10653"
tags: ["FG-DSA", "频域先验", "密集预测"]
---

# FG-DSA: Frequency-Guided Depthwise Separable Attention for Efficient Dense Prediction

提出FG-DSA用FFT高通滤波注入频域先验，以线性复杂度提升密集预测边界与扩散生成细节。

[阅读原文](https://arxiv.org/abs/2611.10653)

## 内容

arXiv:2611.10653v1 Announce Type: new
Abstract: Dense prediction and generative modeling in resource-constrained scenarios remain challenging, as repeated downsampling substantially reduces spatial detail and degrades boundaries. Although recent attention mechanisms have alleviated the problem of semantic ambiguity, they often fail to preserve high-frequency features or do so at the expense of a very high computational cost. In this paper, we propose the Frequency Guided Depthwise Separable Attention for Efficient Dense Prediction (FG-DSA), a novel framework for efficient dense visual understanding and generation. FG-DSA employs a 2D FFT high-pass filtering module to explicitly inject frequency domain priors into the spatial attention mechanism, allowing lightweight networks to recover sharp boundary transitions with linear complexity. A range of experiments show that FG-DSA is effective at recovering fine object boundaries and leads to a consistent performance gain in the task of semantic segmentation. Importantly, we show that FGA-DSA can be used as a module in diffusion-based generative U-Nets, leading to a significant improvement in the detail of the generated images with very little additional parameter and Floating Point Operation (FLOP) cost.
