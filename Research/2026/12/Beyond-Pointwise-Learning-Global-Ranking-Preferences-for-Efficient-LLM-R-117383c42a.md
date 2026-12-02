---
title: "Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02056"
tags: ["GloP", "全局排序", "LLM重排"]
---

# Beyond Pointwise: Learning Global Ranking Preferences for Efficient LLM Reranking

提出GloP将比较感知训练与listwise部署解耦，用RankNet学习全局排序偏好但推理仍逐点打分；在BEIR等基准提升NDCG@10。

[阅读原文](https://arxiv.org/abs/2612.02056)

## 内容

arXiv:2612.02056v1 Announce Type: new
Abstract: Large language model rerankers predominantly follow pointwise or listwise paradigms. Pointwise rerankers score query-passage pairs independently and therefore support parallel inference, but conventional pointwise training does not directly constrain within-query candidate ordering. Listwise rerankers expose candidates jointly and learn such global ranking preferences, but their candidate windows and sequential ranking generation incur substantially higher latency. Does learning global ranking preferences necessarily require costly listwise inference? We answer this question with GloP, which decouples comparison-aware training from listwise deployment. During training, GloP groups candidates by query, derives all strict ranking preferences implied by each observed candidate ordering, and applies RankNet to token-derived scores alongside token cross-entropy. At inference, query grouping and the ranking loss are removed, and the model scores candidates independently as in pointwise reranking. Across three backbones on BEIR, BRIGHT, and TREC-DL, GloP consistently outperforms its pointwise and listwise counterparts while maintaining pointwise-level inference efficiency. Against strong baselines, it achieves the highest average NDCG@10 on each benchmark, outperforming representative pointwise and listwise rerankers as well as rerankers enhanced with chain-of-thought reasoning. Applied as a plug-in objective, GloP also improves 11 of 12 aggregate results for existing fine-tuned rerankers. These findings show that global ranking preferences can strengthen ranking effectiveness without importing listwise computation into deployment.
