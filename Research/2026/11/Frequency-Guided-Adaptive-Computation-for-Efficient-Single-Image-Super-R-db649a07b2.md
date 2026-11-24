---
title: "Frequency-Guided Adaptive Computation for Efficient Single-Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.06975"
tags: ["超分辨率", "稀疏计算", "频域引导"]
---

# Frequency-Guided Adaptive Computation for Efficient Single-Image Super-Resolution

提出频域引导的非参数稀疏计算策略，为CNN与Transformer超分骨干减少23.6-49.2% FLOPs。

[阅读原文](https://arxiv.org/abs/2505.06975)

## 内容

arXiv:2505.06975v2 Announce Type: replace
Abstract: Efficient single-image super-resolution (SISR) can benefit from allocating computation according to spatially varying reconstruction difficulty, rather than uniformly processing the entire image. In this paper, we propose a frequency-guided sparse computation framework that derives input-adaptive execution policies without introducing learnable routing modules. The policy is constructed directly from the frequency responses of each input image through non-parametric response partitioning and morphological context propagation. Under the evaluated synthetic degradation shifts, this design yields more stable computation allocation than the compared adaptive methods. The resulting binary mask activates computation around frequency-responsive structures while bypassing redundant regions. We further decouple the shared non-parametric policy construction from architecture-specific sparse execution mechanisms for convolutional and Transformer-based SR backbones. For CNNs, dense convolution is reformulated as a masked projection over active local neighborhoods. For window-based Transformers, the pixel-level policy is aggregated into window-level execution decisions, allowing inactive windows to bypass the attention and feed-forward branches during inference. Across five CNN and Transformer backbones, the proposed implementations reduce floating-point operations (FLOPs) by 23.6-49.2% and measured runtime by 10.6-32.0%, while maintaining comparable reconstruction quality.
