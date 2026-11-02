---
title: "DecisionRank: On-Policy Distillation for Decision-Model Rerankers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42128"
tags: ["DecisionRank", "策略蒸馏", "重排序"]
---

# DecisionRank: On-Policy Distillation for Decision-Model Rerankers

提出DecisionRank，用item-space on-policy蒸馏迁移排序知识，1.7B在TREC DL19-23超过27B教师，8B推理快24.5倍。

[阅读原文](https://arxiv.org/abs/2610.42128)

## 内容

arXiv:2610.42128v1 Announce Type: new
Abstract: Decision models target structured tasks by directly predicting choices or scores, avoiding autoregressive decoding latency. However, transferring a generative LLM's ranking knowledge to a decision model remains challenging: the teacher expresses preferences through a ranked list of document ID sequences, while the student determines the ranking using scores from the first-token position. To bridge this gap, we introduce DecisionRank, a decision model trained through item-space on-policy distillation (OPD). Item-space OPD constructs the student's rollout by sorting its document scores into a ranked sequence. A generative teacher takes the resulting ranking list as inputs and provides conditional feedback to directly supervise those scores. Combined with offline ranking supervision, DecisionRank achieves state-of-the-art performance on both general and reasoning-intensive retrieval benchmarks such as TREC DL, BEIR, and BRIGHT. Across four benchmarks, item-space OPD consistently outperforms alternative training objectives. Even at 1.7B parameters, DecisionRank surpasses its 27B generative teacher on TREC DL19--23. At 8B, it outperforms its generative listwise counterpart while running $24.5\times$ faster on TREC DL and $16.7\times$ faster on BRIGHT.
