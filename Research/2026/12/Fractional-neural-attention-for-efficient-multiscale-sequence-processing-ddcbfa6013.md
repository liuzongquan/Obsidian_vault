---
title: "Fractional neural attention for efficient multiscale sequence processing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.10208"
tags: ["分数阶注意", "多尺度", "Transformer"]
---

# Fractional neural attention for efficient multiscale sequence processing

提出分数阶神经注意力，用Lévy扩散核实现多尺度交互并给出扩散方程解释。

[阅读原文](https://arxiv.org/abs/2511.10208)

## 内容

arXiv:2511.10208v2 Announce Type: replace-cross
Abstract: Attention mechanisms are central to the computational power of Transformer models, yet the principles that make self-attention effective and how to extend them remain incompletely understood. Inspired by multiscale biological attention and dynamical systems theory, we introduce Fractional Neural Attention (FNA), a neuroscience-grounded framework for multiscale information processing. FNA models token interactions using kernels inspired by L\'evy diffusion, combining local interactions with occasional long-range jumps to capture dependencies across multiple scales. We provide a mechanistic account of this behavior by deriving a fractional diffusion equation governing FNA dynamics, showing that the resulting attention graphs exhibit larger spectral gaps and shorter effective path lengths, consistent with faster information mixing and increased expressivity. Empirically, FNA attains competitive text-classification performance even with a single layer and a single head and yields improvements in image processing and neural machine translation. Finally, using diffusion maps, we obtain low-dimensional representations of FNA attention that account for the distribution and intrinsic geometry of the token embeddings. Together, these results connect self-attention to stochastic dynamics and geometry, offering an interpretable, neuroscience-motivated route to more efficient and expressive attention mechanisms.
