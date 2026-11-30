---
title: "UniCoRn: A Benchmark for Unified Compression and Reranking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35302"
tags: ["UniCoRn", "压缩重排", "RAG"]
---

# UniCoRn: A Benchmark for Unified Compression and Reranking

发布UniCoRn三层基准，统一评估RAG压缩与重排序，覆盖17数据集10领域5语言。

[阅读原文](https://arxiv.org/abs/2611.35302)

## 内容

arXiv:2611.35302v1 Announce Type: cross
Abstract: Reranking and context compression are complementary strategies for identifying relevant document context in retrieval-augmented generation. Despite recent methods that combine both, their joint evaluation remains limited. Existing benchmarks measure end-task accuracy in clean retrieval settings, revealing little about why methods fail or how compression interacts with reranking. We introduce UniCoRn, a three-tier benchmark for unified evaluation of compression and reranking. The first tier, unit testing, isolates compression failure modes under controlled, retrieval-free settings. The second-tier, integration testing, evaluates reranking and compression over a fixed retrieval pool spanning 17 datasets, 10 domains, and 5 languages. The final, system testing, measures robustness inside search agents with dynamic retrieval. Further, we introduce metrics for preservation of answer-critical evidence and reranking-pruning alignment. We evaluate 11 compression methods while training models for both hard and soft compression, enabling a direct comparison between the two regimes.
