---
title: "Faster and Better Query (FBQ): Learning Future-Position Probes from the First Generated Token"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33679"
tags: ["FBQ", "KV缓存", "伪查询"]
---

# Faster and Better Query (FBQ): Learning Future-Position Probes from the First Generated Token

论文提出FBQ，用首token嵌入学习未来位置偏移构造伪查询，在LongBench同缓存预算下接近8步Lookahead Q-Cache。

[阅读原文](https://arxiv.org/abs/2611.33679)

## 内容

arXiv:2611.33679v1 Announce Type: new
Abstract: When a large language model (LLM) evicts prompt keys and values at the end of prefill, it must decide what to keep before it sees the queries from subsequent decoding steps. Generating a draft continuation can approximate those queries at the cost of extra autoregressive steps. Can we use the embedding of the first output token, already available from the final prefill logits, to construct low-cost pseudo queries that approximate future decoding queries? We start with FTQ-8, which places eight copies of the first token ID at consecutive future positions and reads their attention to the prompt in one causal forward pass. Each copy sees a different prefix, but a generic opening such as the offers a poor literal guess for seven successive tokens. Faster and Better Query (FBQ) preserves the first embedding and learns an additive offset at each of the seven remaining positions. We train these offsets to predict the average prompt attention of a full-cache continuation. On LongBench, FBQ performs comparably to eight-step Lookahead Q-Cache at the same cache budget, using a single forward pass to compute all probe queries.
