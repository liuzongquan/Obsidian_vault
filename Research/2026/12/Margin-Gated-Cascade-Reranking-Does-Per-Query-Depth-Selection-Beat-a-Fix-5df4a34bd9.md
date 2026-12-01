---
title: "Margin-Gated Cascade Reranking: Does Per-Query Depth Selection Beat a Fixed Top-k?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38368"
tags: ["级联重排", "Margin门控", "检索"]
---

# Margin-Gated Cascade Reranking: Does Per-Query Depth Selection Beat a Fixed Top-k?

研究边际门控级联重排，发现按查询选择深度未优于固定top-k，节省主要来自固定重排前3。

[阅读原文](https://arxiv.org/abs/2611.38368)

## 内容

arXiv:2611.38368v1 Announce Type: new
Abstract: Strong cross-encoder rerankers are expensive, which motivates applying them only to as many candidates as each query needs. We study a simple training-free instance of this idea, margin-gated cascade reranking (MGCR): a cheap cross-encoder scores 50 candidates, and a strong cross-encoder re-sorts a top prefix whose length is set per query by the first large gap in the cheap scores. We evaluate it on SciFact, NFCorpus, and FiQA with lexical and dense first stages. At its default setting MGCR uses 14-17x fewer strong-reranker calls than reranking all 50 candidates, with 4.5-5.0x lower modelled reranking latency. The saving does not come from per-query adaptation. In all six settings the default is equivalent to always reranking the top three (paired equivalence within +/-0.01 nDCG@10); reassigning MGCR's prefix lengths to random queries changes nDCG@10 by less than 0.007, with none of 24 tests significant after multiple-comparison correction; and at matched call budgets MGCR is never detectably better than fixed top-k. On FiQA, where full strong reranking helps clearly, the default MGCR loses 0.021-0.035 nDCG@10 against it. Finally, skipping the cheap reranker and applying the strong one directly to the first-stage top-10, at similar latency, is worse than MGCR on two of three BM25 settings but better on FiQA with dense retrieval. We conclude that cheap-score margins are too weak a signal for choosing reranking depth in this setup, and that shuffled-depth and direct-reranking controls are needed before crediting savings to an adaptive gate.
