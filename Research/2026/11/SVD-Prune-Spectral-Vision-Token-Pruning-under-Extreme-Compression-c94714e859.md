---
title: "SVD-Prune: Spectral Vision Token Pruning under Extreme Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02284"
tags: ["SVD-Prune", "视觉token剪枝", "4.18倍加速"]
---

# SVD-Prune: Spectral Vision Token Pruning under Extreme Compression

基于SVD与杠杆分数的免训练视觉token剪枝，最大削减99.3% token，端到端加速4.18倍。

[阅读原文](https://arxiv.org/abs/2611.02284)

## 内容

arXiv:2611.02284v1 Announce Type: new
Abstract: Vision-Language Models (VLMs) and Vision-Language-Action (VLA) models process hundreds of visual tokens, making visual representations a major computational bottleneck. We argue that visual token pruning should be formulated not as identifying individually important tokens, but as preserving the dominant low-rank spectral structure of the visual representation. Based on this formulation, we introduce SVD-Prune, a training-free framework that leverages Singular Value Decomposition (SVD) and statistical leverage scores for globally informed token selection. SVD-Prune is architecture-agnostic and can be applied at different stages of the multimodal pipeline, including encoder-side, decoder-side, and hybrid configurations Extensive experiments across VLM and VLA benchmarks demonstrate strong robustness under extreme compression. SVD-Prune reduces the visual token. SVD-Prune cuts the visual token budget by up to 99.3%, while, at a 16-token budget, encoder-side pruning lowers inference FLOPs by 82.4% and achieves a 4.18x end-to-end speedup, including pruning overhead.
