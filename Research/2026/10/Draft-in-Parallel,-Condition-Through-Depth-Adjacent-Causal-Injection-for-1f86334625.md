---
title: "Draft in Parallel, Condition Through Depth: Adjacent Causal Injection for Speculative Decoding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36173"
tags: ["DSpine", "推测解码", "接受长度+27.8%"]
---

# Draft in Parallel, Condition Through Depth: Adjacent Causal Injection for Speculative Decoding

提出DSpine，通过逐层相邻因果注入与统一迁移空间改进并行推测解码，Qwen3-8B七基准平均接受长度由3.77升至4.82，SGLang吞吐平均提升23.3%。

[阅读原文](https://arxiv.org/abs/2609.36173)

## 内容

arXiv:2609.36173v2 Announce Type: replace-cross
Abstract: Parallel speculative drafting generates multiple candidates in one backbone pass, but independent token selection can produce inconsistent continuations that shorten the accepted prefix. Existing methods mostly leave conditional decoding to a lightweight module after the backbone, which limits the flow of predecessor information to successors. Our analysis of DFlash shows that early positions already form recoverable predictions in shallow layers, and that accurate adjacent predecessors help successors more when they enter earlier. We therefore propose DSpine, a drafter with causal conditioning injection throughout the backbone: at every layer, gated adjacent injection writes each predecessor's predicted feature into its successor, so the causal conditioning chain unfolds over network depth while all positions update in parallel. A unified transfer space built from the target model's output embeddings unifies layer-wise injection with predecessor-conditioned decoding, and layer-wise output-embedding supervision promotes the formation of predicted features in shallow layers. Fused kernels and a transition cache execute both efficiently in parallel within SGLang. Across seven math, code, and chat benchmarks, DSpine achieves the longest acceptance length at both temperatures on Qwen3-4B and Qwen3-8B. At temperature zero on Qwen3-8B, it raises the seven-benchmark mean from DFlash's 3.77 to 4.82 (+27.8%); in SGLang serving tests, it delivers 23.3% higher throughput than DFlash on average. Project page: https://dspine-project.github.io
