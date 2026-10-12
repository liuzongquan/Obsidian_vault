---
title: "Kronecker Product Attention: Memory-Efficient KV Compression via Structured Factorization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12657"
tags: ["KPA", "KV缓存压缩", "克罗内克积"]
---

# Kronecker Product Attention: Memory-Efficient KV Compression via Structured Factorization

提出Kronecker Product Attention，用结构化矩阵因子表示KV，实现最高10倍缓存压缩且性能不降。

[阅读原文](https://arxiv.org/abs/2610.12657)

## 内容

arXiv:2610.12657v1 Announce Type: cross
Abstract: Efficient autoregressive generation is increasingly limited by the memory footprint of the key-value (KV) cache, which grows linearly with sequence length, batch size, and model depth. Existing approaches such as Multi-Query Attention (MQA), Grouped-Query Attention (GQA), Multi-Head Latent Attention (MLA), and Tensor Product Attention (TPA) reduce this cost through different trade-offs, but often sacrifice expressivity, require additional positional-encoding machinery, or impose restrictive low-rank structure. We propose Kronecker Product Attention (KPA), which represents key and value activations as sums of Kronecker products of compact, token-dependent matrix factors. KPA strictly generalizes TPA: rank-one vector-outer-product factorization arises as a degenerate Kronecker split, while non-degenerate matrix factors can represent richer block-structured patterns. We further show that a structured rotary embedding operator matched to the Kronecker representation preserves the relative-position property of RoPE while rotating only the compact factors, removing the need for a decoupled RoPE branch as in MLA. Empirically, KPA matches or exceeds TPA, MHA, MQA, GQA, and MLA across four model scales and nine downstream benchmarks under identical training conditions, while achieving up to 10x KV cache compression. The Kronecker head split is a tuneable hyperparameter that allows practitioners to navigate the compression-accuracy trade-off at design time without architectural changes.
