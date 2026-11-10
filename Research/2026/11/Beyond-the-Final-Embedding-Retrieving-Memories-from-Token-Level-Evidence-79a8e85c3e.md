---
title: "Beyond the Final Embedding: Retrieving Memories from Token-Level Evidence"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.13277"
tags: ["Token级检索", "记忆检索", "Qwen3嵌入"]
---

# Beyond the Final Embedding: Retrieving Memories from Token-Level Evidence

提出利用嵌入模型已计算的上下文token表示进行稀疏token匹配，无需额外训练即提升八个基准记忆检索，查询适配后在Qwen3-Embedding-4B上Recall@10提升13.3点。

[阅读原文](https://arxiv.org/abs/2610.13277)

## 内容

arXiv:2610.13277v3 Announce Type: replace-cross
Abstract: Memory-augmented assistants retrieve evidence from stored conversations and documents to answer queries. Most embedding-based retrievers compare single-vector representations of queries and memories, even when relevance depends on a small part of the content. Such local evidence can be matched to queries using the contextual token representations already computed by the same embedding models. Our method uses sparse token matching to improve retrieval without additional training. Each query token retrieves a small set of matching tokens across candidate memories. The matching scores are aggregated for each memory and combined with whole-memory similarity to rank memories. An optional low-rank query adapter can be trained with supervision while keeping the encoder and stored memory representations fixed. Our method improves retrieval across eight benchmarks and multiple model families without additional training. Query adaptation further increases the gains to 13.3 and 14.3 percentage points in average Recall@10 and NDCG@10 on Qwen3-Embedding-4B. These retrieval gains translate into higher question-answering accuracy on long-term memory benchmarks.
