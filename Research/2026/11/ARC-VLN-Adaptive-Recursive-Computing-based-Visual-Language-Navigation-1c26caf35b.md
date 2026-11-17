---
title: "ARC-VLN: Adaptive Recursive Computing-based Visual-Language Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18696"
tags: ["ARC-VLN", "视觉语言导航", "递归计算"]
---

# ARC-VLN: Adaptive Recursive Computing-based Visual-Language Navigation

提出ARC-VLN按token类型自适应选择视觉token退出深度，在OpenFly上导航误差最低并降低算力与显存。

[阅读原文](https://arxiv.org/abs/2611.18696)

## 内容

arXiv:2611.18696v1 Announce Type: new
Abstract: Efficient aerial visual-language navigation (VLN) requires reducing model storage and inference costs while maintaining instruction-conditioned action prediction. We present ARC-VLN, a token-type-aware recursive computation framework built on a language backbone with shared parameters. ARC-VLN retains full-depth computation for text and action tokens while adaptively selecting exit depths for visual tokens. Representations of early-exiting visual tokens are retained, and active-token compaction shortens the sequences processed by subsequent recursive blocks. To mitigate routing collapse to a single exit depth, we design a dedicated learning strategy that encourages the model to distribute visual tokens across multiple exit depths.On OpenFly's Test-Seen and Test-Unseen subsets, ARC-VLN achieves the lowest navigation error and the highest success rate and success weighted by path length among all compared methods. Meanwhile, it reduces the average number of decision steps per trajectory, total floating-point operations, mean model inference time per trajectory, and average GPU memory usage during inference, indicating its great potential as a VLN backbone for lightweight applications.
