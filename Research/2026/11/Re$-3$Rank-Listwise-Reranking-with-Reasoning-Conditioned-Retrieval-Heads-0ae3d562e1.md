---
title: "Re$^3$Rank: Listwise Reranking with Reasoning-Conditioned Retrieval Heads"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02550"
tags: ["Re3Rank", "重排序", "检索头"]
---

# Re$^3$Rank: Listwise Reranking with Reasoning-Conditioned Retrieval Heads

用推理轨迹作为检索头注意力查询做列表重排，4B模型平均超最强基线3.11 NDCG@10。

[阅读原文](https://arxiv.org/abs/2611.02550)

## 内容

arXiv:2611.02550v1 Announce Type: new
Abstract: Attention-based rerankers score each candidate by the attention mass that retrieval heads route to it from the question, but the question, serving as a fixed query, carries limited information for locating relevant evidence. We propose Re$^3$Rank, a listwise reranker built on reasoning-conditioned retrieval heads (RRHeads). A generator first writes a reasoning trace over the question and the candidates, and a scorer then uses the trace tokens as the attention query of a few selected RRHeads, reading relevance as continuous scores. We present a straight-through estimator to propagate the ranking loss through the discrete trace, so that the generator and the scorer can be trained jointly for ranking. Averaged over 9 benchmarks, Re$^3$Rank outperforms 11 baseline rerankers: our 4B variant exceeds the strongest baseline by 3.11 NDCG@10 points on average, and even our 0.6B variant surpasses rerankers with up to 32B parameters.
