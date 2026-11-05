---
title: "AGORA: Reliability-Aware Aggregation of LLM Judges via Item-Response Theory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05556"
tags: ["AGORA", "LLM评审聚合", "项目反应理论"]
---

# AGORA: Reliability-Aware Aggregation of LLM Judges via Item-Response Theory

论文提出基于项目反应理论的评审聚合方法AGORA，在评审池不均与小样本下优于Dawid-Skene。

[阅读原文](https://arxiv.org/abs/2611.05556)

## 内容

arXiv:2611.05556v1 Announce Type: new
Abstract: LLM-as-a-judge is a common substitute for costly human evaluation, and aggregating several judges is the standard remedy for any single judge's bias. Judge pools mix judges of very different reliability, while the human-labeled sets that validate them hold a few hundred items or fewer. In this regime the per-item mean weights weak judges as heavily as strong ones, and confusion-table models such as Dawid-Skene must estimate a per-judge error table from too few items. We propose AGORA (Aggregation Of Reliability-weighted Assessments), an item-response-theory aggregator that places every item on one latent quality scale and describes each judge by a sensitivity parameter and ordered rating thresholds, so judge reliability is learned from all items jointly and without human labels. Across three benchmarks, AGORA matches or exceeds Dawid-Skene on large evaluation sets, and its advantage widens as the set shrinks toward a few hundred items. It remains accurate as pools grow more uneven, a label-free dispersion statistic indicates in advance when trust weighting helps, and its learned trust weights track per-judge human validity.
