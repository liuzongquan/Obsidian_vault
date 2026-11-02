---
title: "SparseGDN: Chunk Sparse in Linear Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41420"
tags: ["门控Delta网络", "块稀疏", "预填加速"]
---

# SparseGDN: Chunk Sparse in Linear Attention

提出SparseGDN分块稀疏近似加输入相关递归事件选择，仅保留约29%递归事件即获1.50至1.94倍预填加速。

[阅读原文](https://arxiv.org/abs/2610.41420)

## 内容

arXiv:2610.41420v1 Announce Type: cross
Abstract: Gated Delta Networks (GDNs) offer linear-time sequence modeling, yet long-context prefill remains costly due to dense intra-chunk computation, recurrent-state updates, and intermediate state storage. We introduce SparseGDN, a hardware-aware framework that combines structured intra-chunk approximation with input-dependent recurrent-event selection while producing outputs for every token. A block-adjacent solver reduces local Delta-solve computation, while a dynamic selector allocates recurrent-update budgets across head pairs. The GPU implementation materializes updates only for selected events and reconstructs token outputs using compact state snapshots and group-local interactions, reducing computation and memory traffic. We evaluate SparseGDN on Qwen3.5-4B and Qwen3.5-9B across RULER tasks and context lengths from 4K to 128K. Retaining approximately 29% of recurrent events on average, SparseGDN achieves 1.50-1.94x GDN-core prefill speedups over native FLA kernels, including online selection overhead.
