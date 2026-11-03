---
title: "Autoregressive Image Generation with Linear Complexity: A Spatial-Aware Decay Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.01652"
tags: ["LASAD", "线性注意力", "图像生成"]
---

# Autoregressive Image Generation with Linear Complexity: A Spatial-Aware Decay Perspective

提出空间感知衰减线性注意力LASAD，缓解光栅扫描导致的虚假局部性偏差，在质量与推理成本间取得更好权衡。

[阅读原文](https://arxiv.org/abs/2507.01652)

## 内容

arXiv:2507.01652v2 Announce Type: replace-cross
Abstract: Autoregressive (AR) models have recently emerged as a promising paradigm for image generation, as they can model visual tokens through the same next-token prediction principle that underlies large language models. However, most competitive AR image generators still rely on Transformer attention, whose quadratic token interaction cost and growing key-value cache become increasingly expensive for high-resolution visual sequences. Linear attention provides an attractive route to efficient AR generation, but our study shows that directly importing linear or decay-based attention from language modeling leads to clear quality degradation. We identify a key cause: after a 2D token map is flattened by raster scan, 1D sequence locality no longer faithfully reflects spatial locality, and conventional decay mechanisms may introduce a false-locality bias at row transitions. To address this problem, we propose Linear Attention with Spatial-Aware Decay (LASAD), a simple recurrent attention mechanism that modulates decay according to the original 2D token geometry while preserving linear complexity. Built upon this layer, LASADGen replaces standard attention in an AR image generator with spatial-aware linear attention. Experiments on ImageNet demonstrate that LASADGen achieves a favorable quality-efficiency tradeoff, improving generation quality over linear-attention baselines while reducing inference cost and memory usage compared with Transformer-based AR models.
