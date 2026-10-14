---
title: "AReA: Adaptive Receptive-Field Attention for Efficient High-Resolution Diffusion Transformers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17227"
tags: ["AReA", "扩散Transformer", "自适应感受野"]
---

# AReA: Adaptive Receptive-Field Attention for Efficient High-Resolution Diffusion Transformers

提出AReA免训练注意力机制，使DiT感受野随去噪从粗到细变化，提升高分辨率生成效率。

[阅读原文](https://arxiv.org/abs/2610.17227)

## 内容

arXiv:2610.17227v1 Announce Type: new
Abstract: Generating images beyond the training resolution of Diffusion Transformers (DiTs) remains challenging, as the number of tokens grows rapidly with resolution, full attention becomes expensive, and outputs often suffer from structural distortions and degraded detail. We identify uniform full attention as the common source of both problems. Attending to all tokens at every step causes quadratic cost and exposes the model to more tokens and relative distances beyond the training range, pushing the model out of distribution. We observe that attention's effective receptive field narrows during denoising, from global in early steps that form structure to local in later steps that refine details. We propose AReA, a training-free attention mechanism whose receptive field evolves from coarse to fine, following the denoising progression. In early steps, AReA applies cross-scale coarse attention over downsampled keys and values, capturing global context, while in later steps it applies local attention within progressively shrinking windows. Without additional parameters or training, experiments show that AReA consistently outperforms state-of-the-art training-free baselines across target resolutions and different models, while also being faster and more efficient.
