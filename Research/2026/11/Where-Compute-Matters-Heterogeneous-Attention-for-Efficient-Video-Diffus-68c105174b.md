---
title: "Where Compute Matters: Heterogeneous Attention for Efficient Video Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.31050"
tags: ["HetA-DiT", "视频扩散", "稀疏注意力"]
---

# Where Compute Matters: Heterogeneous Attention for Efficient Video Diffusion

提出异构注意力机制，仅约20%不确定token走全局注意力，在Wan系列模型上自注意力最高加速3.78倍且质量保持。

[阅读原文](https://arxiv.org/abs/2609.31050)

## 内容

arXiv:2609.31050v2 Announce Type: replace
Abstract: Efficient video generation requires reducing the quadratic cost of self-attention over long spatiotemporal token sequences. Denoising difficulty varies across video regions and evolves throughout generation, motivating an adaptive allocation of global context. We introduce HetA-DiT, a heterogeneous attention mechanism that routes uncertain tokens through global attention and processes more reliable tokens with local attention. A lightweight uncertainty branch is trained with an uncertainty-aware distribution-matching objective. At inference, its preceding-step predictions are shared across attention heads and reused across blocks, without an additional Transformer evaluation. We evaluate DMD-distilled Wan2.2-5B, Wan2.1-1.3B and Wan2.1-14B models. VBench across all three models, together with VBench2.0 and human preference evaluations on 5B, shows that HetA achieves a favorable quality-efficiency trade-off while routing only approximately 20\% of tokens through global attention. Across Wan2.1-1.3B and Wan2.2-5B/14B benchmarks on A100, HetA achieves up to 3.78x self-attention and 2.23x Transformer-block speedups over dense FlashAttention. Complete-denoising speedups grow with model size and sampling schedule, with composed runtime measurements projecting up to 2.06x for a 14B expert with 50-step sampling.
