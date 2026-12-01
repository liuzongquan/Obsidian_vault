---
title: "Beyond Sparse Weights: When Is Attention Compressible?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.21541"
tags: ["CertKV", "KV缓存压缩", "128K上下文"]
---

# Beyond Sparse Weights: When Is Attention Compressible?

提出CertKV免训练KV缓存压缩器，按值分散度分配预算并保留尾部汇总槽，64K上下文缓存从8.59GB降至0.86GB。

[阅读原文](https://arxiv.org/abs/2608.21541)

## 内容

arXiv:2608.21541v2 Announce Type: replace-cross
Abstract: KV-cache compression is often justified by attention maps with a few large weights. This is incomplete: large weights may not contain most of the mass, omitted values can cancel, and preserving the attention output may not preserve the task. We separate these questions. Global score gaps---not threshold counts---determine how many tokens are needed to retain a target mass. For a realized row, the weighted sum of omitted values is the exact missing statistic. A controlled retrieval--aggregation model explains when truncation helps and when it hurts. These results motivate CertKV, a training-free compressor that reserves one tail-summary slot per head and allocates the rest by value dispersion. Under matched budgets, CertKV ranks among the top two compressed point estimates in seven of nine LongBench-v2 settings. At 128K it ranks alongside Ada-KV on RULER. A packed Llama prototype reduces persistent cache storage from 8.59 to 0.86 GB at 64K. Compressibility depends on the mass, values, future queries, and task---not on a sparse-looking map alone.
