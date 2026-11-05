---
title: "Learning Optimal Lattice Vector Quantizers for End-to-end Neural Image Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2411.16119"
tags: ["格点矢量量化", "神经压缩", "率失真"]
---

# Learning Optimal Lattice Vector Quantizers for End-to-end Neural Image Compression

提出面向潜特征样本分布的率失真最优格点矢量量化码本，提升神经图像压缩性能。

[阅读原文](https://arxiv.org/abs/2411.16119)

## 内容

arXiv:2411.16119v2 Announce Type: replace-cross
Abstract: It is customary to deploy uniform scalar quantization in the end-to-end optimized Neural image compression methods, instead of more powerful vector quantization, due to the high complexity of the latter. Lattice vector quantization (LVQ), on the other hand, presents a compelling alternative, which can exploit inter-feature dependencies more effectively while keeping computational efficiency almost the same as scalar quantization. However, traditional LVQ structures are designed/optimized for uniform source distributions, hence nonadaptive and suboptimal for real source distributions of latent code space for Neural image compression tasks. In this paper, we propose a novel learning method to overcome this weakness by designing the rate-distortion optimal lattice vector quantization (OLVQ) codebooks with respect to the sample statistics of the latent features to be compressed. By being able to better fit the LVQ structures to any given latent sample distribution, the proposed OLVQ method improves the rate-distortion performances of the existing quantization schemes in neural image compression significantly, while retaining the amenability of uniform scalar quantization. Code is available at: https://github.com/xzhang9308/OLVQ.
