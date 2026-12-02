---
title: "AttnEx: Sparse-Attention Indexing with Per-Layer Head Allocation and Streaming Top-k"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01233"
tags: ["稀疏注意力", "长上下文", "AttnEx"]
---

# AttnEx: Sparse-Attention Indexing with Per-Layer Head Allocation and Streaming Top-k

提出AttnEx按层分配注意力头并融合top-k选择，在128K基准保持质量并将TTFT提速至1.52倍。

[阅读原文](https://arxiv.org/abs/2612.01233)

## 内容

arXiv:2612.01233v1 Announce Type: cross
Abstract: Trainable sparse attention reduces long-context inference cost by using a multi-head indexer to select a fixed number of keys k per query in each layer. The indexer still scores every preceding key with a uniform head count, making long prefill compute-intensive, and its score matrix competes with the key-value (KV) cache for GPU memory. Existing methods reduce scoring through cross-layer reuse or coarse block filtering, but either can miss relevant keys. Attention Express (AttnEx) sizes each layer's indexer by its attention coverage, the share of attention probability mass captured by the selected keys. AttnEx also fuses key scoring with exact top-k selection and writes only surviving candidates. With about 15 heads per layer instead of 64 in DeepSeek-V3.2 and 32 in GLM-5.1, AttnEx keeps quality comparable to the original indexers on eight 128K-token benchmarks. In vLLM on eight H200 GPUs, AttnEx speeds up time to first token (TTFT) by up to 1.52x within the native context windows and 1.76x at 1M tokens under the default 512 MB score-matrix budget.
