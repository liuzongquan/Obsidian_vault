---
title: "OmniSpectra: A Unified Foundation Model for Universal Spectra Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.15351"
tags: ["OmniSpectra", "光谱基础模型", "连续坐标"]
---

# OmniSpectra: A Unified Foundation Model for Universal Spectra Representation Learning

提出波长原生光谱基础模型OmniSpectra，用连续坐标掩码自编码器统一跨仪器光谱表示，仅12.2M参数达SOTA。

[阅读原文](https://arxiv.org/abs/2601.15351)

## 内容

arXiv:2601.15351v2 Announce Type: replace-cross
Abstract: Standard sequence models encode position by token rank rather than physical coordinate, typically forcing practitioners to destructively resample continuous physical signals such as spectra observed across heterogeneous instruments. We identify this coordinate mismatch as a structural limitation in cross-instrument representation learning, and propose OmniSpectra, a wavelength-native foundation model for spectral representation learning: a continuous-coordinate masked autoencoder that discards the integer pixel indexing of sequence modeling. Mapping physical coordinates to a logarithmic basis turns the multiplicative scaling induced by cosmological redshift into a uniform additive shift. In continuous rotary position embeddings, this shared shift cancels from relative token distances rather than producing grid-dependent positional distortion. We further counter the spectral bias inherent to implicit neural decoders with a physics-grounded, resolution-gated Fourier decoder that provides anti-aliasing. Pretrained on eight surveys and benchmarked against seven baselines, our model reaches state-of-the-art performance with only 12.2M parameters while outperforming substantially larger models, indicating that encoding physical structure can substitute for parameter scale.
