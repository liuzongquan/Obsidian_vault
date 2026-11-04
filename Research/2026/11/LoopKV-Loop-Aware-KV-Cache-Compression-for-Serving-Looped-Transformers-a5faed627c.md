---
title: "LoopKV: Loop-Aware KV Cache Compression for Serving Looped Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04137"
tags: ["LoopKV", "KV缓存", "Ouro"]
---

# LoopKV: Loop-Aware KV Cache Compression for Serving Looped Transformers

提出循环感知KV缓存压缩，在Ouro-1.4B上KV少存35%且吞吐为KIVI-4的1.7至2.2倍。

[阅读原文](https://arxiv.org/abs/2611.04137)

## 内容

arXiv:2611.04137v1 Announce Type: cross
Abstract: Looped transformers apply a shared block several times per token to improve accuracy without adding parameters. For models such as Ouro that keep a separate key-value (KV) cache per loop, cache memory limits the batch size that amortizes repeated weight reads. Uniform-bit quantization and fixed rules per loop do not allocate precision according to each layer's sensitivity in each loop. Measurements on Ouro show that quantization sensitivity varies across (loop, layer) cells, and the sum of individual cell damages approximates the overall output damage. Sharing damage also varies by cell, with later loops generally tolerating sharing better. Skipping low-attention values to save reads produces errors that compound across loops. LoopKV uses a one-time offline profile to choose 4-bit storage, 2-bit storage or reuse of the final loop's KV for each cell. The planner minimizes reads under budgets for predicted damage and storage. During decoding, each loop reads the high 2 bits of each 4-bit value and fetches the low bits only where its own attention weights require 4-bit precision. A single fused kernel in vLLM executes the plan. Serving Ouro-1.4B on one RTX PRO 6000, the memory-optimized LoopKV-M plan stores 35% less KV than uniform 4-bit quantization (KIVI-4) on the same fused kernel and CUDA graph. It sustains 1.7-2.2x KIVI-4's goodput under a latency service-level objective with a 16K-token maximum length. None of its averages on six public benchmarks falls significantly below BF16's.
