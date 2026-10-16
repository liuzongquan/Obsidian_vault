---
title: "N-Gram Memories at Two Bits: Quantizing Lookup Tables in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21810"
tags: ["条件记忆", "2比特量化", "DeepSeek"]
---

# N-Gram Memories at Two Bits: Quantizing Lookup Tables in Large Language Models

提出压缩表示Conditional Program重建所需行，2比特编码比最近邻量化降低输出KL 41-63%，将DeepSeek表存储从203GB降至51GB。

[阅读原文](https://arxiv.org/abs/2610.21810)

## 内容

arXiv:2610.21810v1 Announce Type: cross
Abstract: Conditional memory expands language-model capacity through selective lookup, but the full embedding table must remain available for every possible input. We introduce Conditional Program (CP), a compressed representation that reconstructs only the rows an input requests. CP represents each row by a short code and a local scale, with a reconstruction program shared across the table. We instantiate this representation with a Gaussian trellis, norm restoration and independently decodable row records. CP's two-bit code lowers output KL by 41--63\% relative to 2-bit round-to-nearest. Analysis across three trained n-gram memory families shows that Gaussian-like coordinate statistics coexist with learned relationships among rows; at matched storage budgets, the shared trellis outperforms the fitted codebooks and low-rank residual variants we test. For DeepSeek, it reduces table storage from 203GB to 51GB, leaving room for larger workloads when the table is kept on GPU.
