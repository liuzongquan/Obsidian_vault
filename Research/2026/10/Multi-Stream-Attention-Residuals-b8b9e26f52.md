---
title: "Multi-Stream Attention Residuals"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13630"
tags: ["MSAR", "注意力残差", "MoE预训练"]
---

# Multi-Stream Attention Residuals

提出多流注意力残差MSAR，18B/28B MoE在12项下游基准超越残差变体，等损失算力加速1.58倍。

[阅读原文](https://arxiv.org/abs/2610.13630)

## 内容

arXiv:2610.13630v1 Announce Type: new
Abstract: Attention Residuals (AttnRes) enables content-dependent retrieval over network depth, which can be viewed as single-stream softmax attention along the depth axis. Inspired by the success of multi-head attention along the sequence axis, we introduce Multi-Stream Attention Residuals (MSAR), an extension of AttnRes that generalizes this mechanism to multi-head depth attention, yielding substantial performance gains with minimal additional overhead. MSAR draws stream diversity from sequence context through multi-scale causal convolutions, allowing different heads to retrieve historical representations through distinct contextual views while preserving the integrity of the hidden representation. The retrieved streams are combined through lightweight adaptive mixing to generate the single-stream layer input. By retaining single-stream sources and expanding them on demand, MSAR supports multi-stream computation without requiring persistent multi-stream storage or communication. Across all 12 downstream benchmarks at the 18B and 28B MoE scales, MSAR consistently outperforms prior residual variants, including standard residual connections, manifold-constrained Hyper-Connections (mHC), and AttnRes. Scaling-law experiments yield an iso-loss compute speedup of $1.58\times$ over the standard residual baseline, compared with $1.35\times$ for AttnRes and $1.30\times$ for mHC. These results make MSAR a promising residual architecture for large-scale pre-training.
