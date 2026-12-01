---
title: "HeatKV: Head-tuned KV-cache Compression for Visual Autoregressive Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.14877"
tags: ["HeatKV", "KV缓存压缩", "视觉自回归"]
---

# HeatKV: Head-tuned KV-cache Compression for Visual Autoregressive Modeling

提出按注意力头定制的KV缓存压缩方法HeatKV，在Infinity-2B上实现2倍内存压缩并保持图像质量。

[阅读原文](https://arxiv.org/abs/2605.14877)

## 内容

arXiv:2605.14877v3 Announce Type: replace
Abstract: Visual Autoregressive (VAR) models have recently demonstrated impressive image generation quality while maintaining low latency. However, they suffer from severe KV-cache memory constraints, often requiring gigabytes of memory per generated image. We introduce HeatKV, a novel compression method that adapts cache allocation in each head based on its attention to previously generated scales. Using a small offline calibration set, the attention heads are ranked according to their attention scores over prior scales. Based on this ranking, we construct a static pruning schedule tailored to a given memory budget. Applied to the Infinity-2B model, HeatKV achieves $2 \times$ higher compression ratio in memory allocation for KV cache compared to existing methods, while maintaining similar or better image fidelity, prompt alignment and human perception score. Our method achieves a new state-of-the-art (SOTA) for VAR model KV-cache compression, showcasing the effectiveness of fine-grained, head-specific cache allocation. Code and calibration script available at https://github.com/arm-research/heatkv.
