---
title: "EviCastKV: Query-Conditioned Multimodal KV Cache Compression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36649"
tags: ["EviCastKV", "KV缓存压缩", "多模态"]
---

# EviCastKV: Query-Conditioned Multimodal KV Cache Compression

提出EviCastKV查询条件多模态KV缓存压缩，在匹配容量下提升质量并降低请求时延。

[阅读原文](https://arxiv.org/abs/2611.36649)

## 内容

arXiv:2611.36649v1 Announce Type: cross
Abstract: Multimodal large language models produce large key--value (KV) caches, making compression a joint problem of evidence retention, physical allocation, and execution cost. We present EviCastKV, a training-free approach to query-conditioned cache construction with exact-retention and shared-source configurations. Exact retention combines prompt-conditioned demand, value-sensitive inter-modal coverage, and routed planning. A shared capacity transaction packs selected original K/V entries under an initial physical-byte budget while preserving positions. Across two LLaVA checkpoints, matched-capacity experiments show that EviCastKV improves COCO CIDEr from 107.84 to 111.48 over a local VL-Cache implementation at 40 MiB, with 19.65% lower mean request time. On MileBench at 16 MiB, it improves ROUGE-L by 2.21 points and Accuracy by 18.75 percentage points over a local LOOK-M implementation, with 38.6% lower request time. Prompt Top-K remains competitive in quality. EviCastKV's shared-source configuration quantizes a common projection input, protects selected entries exactly, and reconstructs layer-local operands. On 256 inspected COCO images, it uses 41.14/73.22 MiB initial/final decode-owned storage and scores 119.77 CIDEr. Together, these configurations characterize complementary quality--latency and storage trade-offs in query-conditioned multimodal cache construction.
