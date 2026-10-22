---
title: "Pair Difficulty Matters: Rethinking Pairwise LLM-as-a-Judge Evaluation and Consistency"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37577"
tags: ["LLM-as-judge", "成对比较", "难度分层"]
---

# Pair Difficulty Matters: Rethinking Pairwise LLM-as-a-Judge Evaluation and Consistency

论文论证位置偏差、传递性等评判代理指标受近秩对主导，主张按秩差条件评估LLM评审并与人类排名对照。

[阅读原文](https://arxiv.org/abs/2609.37577)

## 内容

arXiv:2609.37577v2 Announce Type: replace
Abstract: Large Language Model judges are widely used to rank texts and text-generating systems through pairwise comparison, and their reliability is typically assessed via three proxies: position bias, transitivity, and pairwise agreement (self- or human-labeled). Because these proxies drive judge selection and benchmarking, a substantial literature reporting that judges perform poorly on them risks steering practitioners away from otherwise capable evaluators. We argue this assessment is misleading. Under the Bradley--Terry geometry underlying pairwise aggregation, each proxy is dominated by close-rank-gap pairs, where inconsistency is information-theoretically expected and individual verdicts contribute little to the aggregate ranking; far-gap pairs carry the ranking signal but barely move the proxies. We formalize this argument and validate it in a controlled simulation and on two human-rated corpora: the proxies correlate only weakly with ranking accuracy against gold, and their predictive component concentrates in the far-gap regime. Judges should therefore be assessed on rank-gap-conditional metrics, ideally against human rankings. Code at https://github.com/brunobrocai/PairDifficulty.
