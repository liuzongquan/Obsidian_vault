---
title: "Cascaded Retrieval with Cross-Modal Query Refinement for Efficient Visual Document Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20367"
tags: ["SCOUT", "级联检索", "视觉文档"]
---

# Cascaded Retrieval with Cross-Modal Query Refinement for Efficient Visual Document Search

提出两路级联检索框架SCOUT用于视觉文档搜索，查询延迟最高改善80.7倍，NDCG超SOTA最多7.8%。

[阅读原文](https://arxiv.org/abs/2610.20367)

## 内容

arXiv:2610.20367v1 Announce Type: new
Abstract: Retrieving information from visually rich documents requires matching queries against pages that contain complex evidence in tables, figures, and layout-dependent structures. Current vision-language retrievers address this but incur query-time costs that grow with corpus size and are impractical to scale. We propose SCOUT, a cascaded two-track retrieval framework that separates retrieval performance from exhaustive search. The visual track first uses a lightweight parent retriever to filter the corpus to a compact candidate pool, then applies a stronger multi-vector reranker only to those candidates. In parallel, a semantic track retrieves over hierarchical page and document summaries generated offline to provide a signal complementary to visual matching. The outputs are fused through cross-modal query refinement, which uses semantic scores to adjust the visual query representation before final ranking. We evaluate SCOUT on 4 major benchmarks against 6 baselines and observe a significant query-time latency improvement up to 80.7x (28.8x on average) relative to the best baseline, while exceeding state-of-the-art retrieval performance by up to 7.8% NDCG across all benchmarks.
