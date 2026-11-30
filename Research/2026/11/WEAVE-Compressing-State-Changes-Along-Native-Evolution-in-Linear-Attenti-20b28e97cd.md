---
title: "WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36893"
tags: ["WEAVE", "线性注意力", "状态压缩"]
---

# WEAVE: Compressing State Changes Along Native Evolution in Linear Attention LLMs

WEAVE无需训练即可从原生更新编码线性注意力循环状态，压缩达4.26倍，接入vLLM前缀缓存后TTFT降低最多6.96倍。

[阅读原文](https://arxiv.org/abs/2611.36893)

## 内容

arXiv:2611.36893v1 Announce Type: new
Abstract: A new generation of hybrid linear-attention models replaces much of the growing KV cache with fixed-size recurrent states. Yet agent serving must retain many of these states as checkpoints for prefix reuse across turns and branches, creating substantial GPU-memory pressure and costly prefix recomputation under load. We present WEAVE, a training-free approach that encodes state changes from a shared anchor and efficiently constructs these compact representations from the model's native updates. WEAVE combines shared-anchor residuals, recurrence-driven encoding from native model updates, and periodic compaction with fused GPU kernels for efficient online serving. We evaluate WEAVE on Qwen3.5-35B-A3B and Kimi-Linear-48B across reasoning, long-context, and agentic workloads. WEAVE compresses recurrent checkpoints by up to 4.26x while maintaining task quality and outperforming INT8 and INT4 quantization on all six benchmarks. Integrated into vLLM's native prefix-cache path, the reduced state footprint lowers prefix eviction and recomputation under memory pressure, yielding up to 6.96x lower TTFT and 3.14x higher token goodput under SLO constraints.
