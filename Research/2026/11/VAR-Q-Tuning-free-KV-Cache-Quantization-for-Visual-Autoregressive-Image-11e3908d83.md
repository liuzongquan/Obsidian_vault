---
title: "VAR-Q: Tuning-free KV Cache Quantization for Visual Autoregressive Image and Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05380"
tags: ["VAR-Q", "KV量化", "视觉自回归"]
---

# VAR-Q: Tuning-free KV Cache Quantization for Visual Autoregressive Image and Video Generation

提出VAR-Q免调优KV缓存量化，面向视觉自回归生成，最高降低78.5% KV内存。

[阅读原文](https://arxiv.org/abs/2611.05380)

## 内容

arXiv:2611.05380v1 Announce Type: new
Abstract: Visual autoregressive generation spans two dominant paradigms: next-scale prediction for images and video, and next-frame prediction for video. Both decode block-by-block rather than token-by-token, yielding KV caches whose statistics diverge from those of language models. At scale, KV memory exceeds the weights and limits large-scale deployment caused by a large amount of visual tokens. Our analysis of these caches reveals three findings. First, a small set of massive-value channels carries the functional load: ablating these outlier channels collapses generation, whereas ablating a matched set of inlier channels leaves quality intact. Second, the outliers organize along two axes, feature and block, with magnitudes persistent within each cell and shifting across cells. Third, this structure arises from two independent mechanisms: projection bias and RoPE-induced scattering. Guided by these findings, we propose VAR-Q, a tuning-free KV-cache quantization framework that groups along the same two axes. The generation loop provides block boundaries for free, removing the need for outlier detection or calibration. Paired with bit-packing kernels for runtime memory reduction, VAR-Q delivers low-bit quantization across nine models spanning both paradigms, cutting KV memory by up to 78.5% with negligible quality degradation and enabling 6x larger inference batches.
