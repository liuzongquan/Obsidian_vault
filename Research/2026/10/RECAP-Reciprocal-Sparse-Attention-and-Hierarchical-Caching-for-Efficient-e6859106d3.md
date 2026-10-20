---
title: "RECAP: Reciprocal Sparse Attention and Hierarchical Caching for Efficient Video Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26244"
tags: ["RECAP", "视频扩散加速", "稀疏注意力"]
---

# RECAP: Reciprocal Sparse Attention and Hierarchical Caching for Efficient Video Diffusion

论文提出RECAP耦合稀疏注意力与分层缓存并互惠校正，HunyuanVideo 720p 5秒生成实现3.05倍加速。

[阅读原文](https://arxiv.org/abs/2610.26244)

## 内容

arXiv:2610.26244v1 Announce Type: new
Abstract: Diffusion transformers generate high-quality videos but remain computationally expensive. Sparse attention and temporal caching reduce computation within and across denoising steps, respectively, offering a natural composition. However, predictions produced with sparse attention become sources for temporal reuse, coupling their errors along the sampling trajectory. We observe that improving the accuracy of these sources recovers fidelity without changing the reuse schedule, and that sparsification errors remain directionally aligned across nearby steps, suggesting that correction information can be shared rather than recomputed. These observations motivate RECAP, a training-free method that couples sparse attention with hierarchical caching through reciprocal correction, adaptively coordinated by online error feedback. Cached dense refinement corrects omitted interactions in current sparse estimates, while fresh sparse statistics track input changes and regulate the aging correction. The resulting predictions then renew the sources for whole-step prediction reuse, allowing prediction history to advance between dense refreshes. We evaluate RECAP on multiple video diffusion models against sparse-attention methods, caching methods, and their direct compositions. On HunyuanVideo at 720p 5-second generation, RECAP achieves a 3.05x speedup and outperforms all tested direct compositions in both fidelity and inference speed.
