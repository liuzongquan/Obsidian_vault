---
title: "Understanding the Impact of Label Space Design in Named Entity Recognition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02263"
tags: ["命名实体识别", "标签空间", "两阶段流水线"]
---

# Understanding the Impact of Label Space Design in Named Entity Recognition

在11个葡萄牙语与11个英语语料比较NER标签空间设计，分解式模型宏F1约提升6点。

[阅读原文](https://arxiv.org/abs/2612.02263)

## 内容

arXiv:2612.02263v1 Announce Type: new
Abstract: Standard neural NER models jointly predict entity boundaries and types in a single label space. Our main study compares this approach with a two-stage pipeline and a single-encoder multi-task model on 11 Portuguese corpora. A complementary evaluation on 11 English corpora examines whether the main findings also hold beyond Portuguese. Both factored models improve macro-F1 by about six points over joint tagging, with statistically significant gains in each collection. Larger Pipeline gains are associated with less frequent entity types, and the multi-task results show that the improvement is also obtained with a single encoder. Separating the stages also helps explain where errors arise and motivates span verification, which improves mean F1 in both collections. English error analyses reveal a trade-off: verification reduces spurious spans but misses more entities. These findings show how label-space design affects performance across entity types and how examining individual stages can guide further improvements.
