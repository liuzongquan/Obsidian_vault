---
title: "LoSpAttn: Fast Training-Free Hybrid Attention for Vision and Diffusion Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39521"
tags: ["LoSpAttn", "混合注意力", "推理加速"]
---

# LoSpAttn: Fast Training-Free Hybrid Attention for Vision and Diffusion Transformers

提出LoSpAttn免训练混合注意力，按头层与时间步选择低秩或块稀疏替换，在PixArt-Σ 2K上注意力加速11倍。

[阅读原文](https://arxiv.org/abs/2611.39521)

## 内容

arXiv:2611.39521v1 Announce Type: cross
Abstract: Softmax attention is central to modern vision and diffusion transformers, but its quadratic complexity in tokens remains a major computational bottleneck. Uniformly replacing softmax attention with linear or sparse attention in large pretrained models often degrades performance, as attention rank and sparsity vary across heads and layers, and additionally across denoising timesteps in diffusion transformers. We show that selectively exploiting these two complementary structures enables inference acceleration in large pretrained models while retaining competitive task performance, with the largest gains at long token sequences. In particular, we propose Low-Rank and Sparse Attention (LoSpAttn), a training-free hybrid framework that uses fast, one-time calibration to select low-rank or block-sparse replacements, retaining exact softmax when neither is sufficiently accurate. For reliable low-rank replacement, we develop a numerically stable Nystr\"om approximation using symmetric kernel lifting and preconditioning, with theoretical error guarantees for normalized attention. Experiments on ViT-Large, DiT-XL/2, and PixArt-$\Sigma$ demonstrate inference acceleration while maintaining classification accuracy and generation quality comparable to the original pretrained models. For example, on PixArt-$\Sigma$ at 2K resolution ($16{,}384$ tokens), LoSpAttn achieves up to $1.4\times$ end-to-end and $11\times$ attention speedup over the FlashAttention-2. Code provided at https://github.com/J-Karthik-palaniappan/LospAttn
