---
title: "MEROS: The More a ViT Sees, the Less Precise It Needs to Attend"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40234"
tags: ["MEROS", "免训练加速", "ViT注意力"]
---

# MEROS: The More a ViT Sees, the Less Precise It Needs to Attend

利用远场注意力扩散特性做分层采样，免训练替换自注意力，2048像素下骨干提速超3.8倍。

[阅读原文](https://arxiv.org/abs/2611.40234)

## 内容

arXiv:2611.40234v1 Announce Type: cross
Abstract: Vision foundation models rely on global self-attention for dense representations, whose quartic cost dominates the compute of high-resolution perception. Existing training-free acceleration methods either select tokens or average token groups, both introducing systematic attention bias. We find that high-resolution attention combines a sharp local peak with a far field that is diffuse yet dominant: holding most attention mass despite spreading it thinly across distant tokens. For this diffuse far field, inverse-rate-weighted random sampling yields an unbiased estimate that rivals even the best same-size key selection. We further prove that its error bound halves as the image side doubles. Building on this finding, we introduce MEROS, a training-free operator for replacing self-attention in pretrained models. It computes each query's local tile exactly and samples the far field at stratified positions. Since sampling is input-independent, all queries in a tile share the same far-field sample in one dense pass. At 2048 px, each patch query reads $7.2\times$ fewer keys. Over 17 segmentation settings on seven foundation models, MEROS loses a median of only 0.17 mIoU while speeding up the backbone by over $3.8\times$. At operator level, MEROS runs $4.0\times$ (1024 px) to $24.8\times$ (8192 px) faster than well-optimized FlashAttention-2.
