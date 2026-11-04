---
title: "EchoKV: Efficient KV Cache Compression via Similarity-Based Reconstruction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.22910"
tags: ["EchoKV", "KV缓存", "轻量重建"]
---

# EchoKV: Efficient KV Cache Compression via Similarity-Based Reconstruction

提出按需切换的KV缓存压缩框架，用轻量网络重建被丢弃的KV分量。

[阅读原文](https://arxiv.org/abs/2603.22910)

## 内容

arXiv:2603.22910v3 Announce Type: replace
Abstract: The increasing memory demand of the Key-Value (KV) cache poses a significant bottleneck for Large Language Models (LLMs) in long-context applications. Existing low-rank KV compression methods reduce this footprint by modifying model projections, limiting the flexibility to switch back to standard full-cache inference when sufficient memory is available. In this paper, we propose EchoKV, a flexible KV cache compression framework that supports on-demand transitions from full KV caching to compressed caching. Unlike traditional compression-decompression paradigms, EchoKV utilizes a lightweight network to reconstruct the discarded KV components from a partial subset, exploiting intrinsic inter-layer and intra-layer similarities among attention heads. We further introduce a lightweight two-stage fine-tuning strategy, requiring only a few minutes on a single A100 GPU for Llama-3.1-8B. Experimental results on LongBench and RULER demonstrate that EchoKV offers a competitive quality-cache trade-off across multiple compression ratios and backbone models while preserving the throughput of full-cache inference in short-context scenarios.
