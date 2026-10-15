---
title: "Graph-free Retrieval with Graph-Modified Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18410"
tags: ["图嵌入检索", "多阶段检索", "稠密向量"]
---

# Graph-free Retrieval with Graph-Modified Embeddings

比较五种离线图嵌入变换，多阶段策略使关联事实检索召回最多提升25.9%。

[阅读原文](https://arxiv.org/abs/2610.18410)

## 内容

arXiv:2610.18410v1 Announce Type: cross
Abstract: Dense vector retrieval can miss evidence connected through intermediate entities, while direct graph retrieval requires access to the graph at query time. We compare five offline graph-based embedding transformations and strategies for using the resulting graph-modified embeddings alongside the originals, without query-time graph access. On a synthetic professional-network benchmark with complete supporting-evidence sets, direct replacement of the original embeddings reduces evidence recovery. Multi-stage strategies improve recovery by using graph-modified embeddings to guide the search while retaining the originals for semantic relevance. On questions requiring linked facts or comparisons among candidates, the strongest configuration improves recovery by up to 25.9% relative to plain vector retrieval. It also matches baseline recovery with 40% fewer returned nodes. Controls confirm that graph information contributes beyond multi-stage retrieval alone. Across the tested methods, retrieval performance depends more on how graph-modified embeddings are used than on how they are produced.
