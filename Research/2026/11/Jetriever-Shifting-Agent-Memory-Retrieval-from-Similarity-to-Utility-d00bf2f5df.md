---
title: "Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21478"
tags: ["Jetriever", "记忆检索", "Jev"]
---

# Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility

论文提出Jetriever用决策分数按效用排序记忆，在InMind间接查询gold首位84.8%，BM25仅1.6%。

[阅读原文](https://arxiv.org/abs/2611.21478)

## 内容

arXiv:2611.21478v1 Announce Type: new
Abstract: A useful memory need not resemble the question it helps answer. Jetriever ranks each stored memory by Jev's decision score for its usefulness to the current question, replacing similarity search with full-pool utility scoring. On InMind's 125 indirect-query tasks, it places the gold exchange first in 84.8% of cases; matched BM25 and MiniLM controls reach 1.6% and 0.0% when indexing user turns. A 20-question comparison separates finding evidence from ranking it: Jev and Qwen3.5 9B each find 90% of gold exchanges by rank 50, while Laya finds 30%; at rank one, Jev reaches 85% and Qwen3.5 9B 40%. On a dimension-proportional random sample of 60 MemoryAgentBench questions, Jetriever's four-dimension score is 55.4%, against 44.3% for ReFind on the same questions. Jev retrieval costs USD 0.00834 per InMind question and USD 0.03103 per MAB question on average. These results show the value of world knowledge, scores that rank decisive memories first, and affordable full-pool scoring.
