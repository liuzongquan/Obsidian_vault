---
title: "SD-Cache: Learnable Memory Consolidation with State-Guided Dynamic Caching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31265"
tags: ["SD-Cache", "KV内存整合", "RAG"]
---

# SD-Cache: Learnable Memory Consolidation with State-Guided Dynamic Caching

提出SD-Cache查询无关的KV记忆整合框架，通过锚点池化与状态引导精修把逐层KV压缩为固定大小工作内存，在受限预算下保持下游性能。

[阅读原文](https://arxiv.org/abs/2611.31265)

## 内容

arXiv:2611.31265v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly deployed as persistent services that must reason over large volumes of external knowledge. Retrieval-augmented generation (RAG) grounds model responses in relevant documents, but the retrieved content must still be encoded and stored in the key-value (KV) cache. As this content accumulates, the cache grows linearly, increasing memory consumption and inference cost. Existing memory-compression methods address this problem either by retaining a subset of cached states or by learning context compressors that map documents to compact latent representations. Despite these advances, consolidating information under tight memory budgets while preserving its usefulness for future queries remains challenging. We investigate how the model's native KV states can be selectively consolidated into a fixed-size working memory without access to future queries. To this end, we introduce SD-Cache (State-guided and Dynamically updated Cache), a query-agnostic KV-memory consolidation framework that operates alongside a frozen generator LLM. SD-Cache learns to consolidate layer-wise KV states into fixed-size memory through selective anchor-based pooling and state-guided refinement, processing new contexts in a single forward pass without context-specific optimisation. Experiments on retrieval-augmented question answering and synthetic long-context benchmarks show that SD-Cache maintains competitive downstream performance under constrained memory budgets.
