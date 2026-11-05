---
title: "HyScale: Scaling Long-Context Training for Learned Sparse Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.32057"
tags: ["HyScale", "稀疏注意力", "长上下文"]
---

# HyScale: Scaling Long-Context Training for Learned Sparse Attention

提出HyScale长上下文训练系统，用FlashTopK与选择重放加速稀疏注意力，GLM-5.1训练提速2.07倍。

[阅读原文](https://arxiv.org/abs/2610.32057)

## 内容

arXiv:2610.32057v3 Announce Type: replace
Abstract: We present HyScale, a long-context training system for learned sparse attention. Learned sparse attention is a promising architecture for million-token contexts, widely adopted in production since DeepSeek-V3.2. Selection, however, grows into the training bottleneck. For each query, it scores every previous token whereas sparse attention reads only $k$; worse, current systems materialize a full score table and repeat selection during recomputation. Our key insight is that the output of selection is not an activation, but rather a set of indices. Building on it, HyScale introduces FlashTopK and selection replay. FlashTopK finds each query's exact top-$k$ on the fly without a score table, while selection replay reuses forward-pass selection in recomputation. Together with holistic system optimizations tackling end-to-end challenges, HyScale speeds up GLM-5.1 training on 1M-token sequences by $2.07\times$ over Megatron-LM on 512 H20 GPUs. It also speeds up the CSA layers of DeepSeek-V4-Flash and the QSA layers of Qwen3.8-Flash-Next by $2.01\times$ and $1.57\times$ at 1M tokens on 32 H800 GPUs.
