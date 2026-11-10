---
title: "CHO-Bench: How Do Context Hints Affect Ad Rankings in LLM Advertising?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11955"
tags: ["CHO-Bench", "LLM广告", "上下文提示"]
---

# CHO-Bench: How Do Context Hints Affect Ad Rankings in LLM Advertising?

论文提出上下文提示优化问题与CHO-Bench，119万次配对评估显示提示可提升广告排名，预算增加收益递减且不同排序器偏好不同维度。

[阅读原文](https://arxiv.org/abs/2611.11955)

## 内容

arXiv:2611.11955v1 Announce Type: cross
Abstract: LLM advertising selects advertisements based on user conversations, where user needs may extend beyond explicit product searches. ChatGPT Ads allows advertisers to provide natural-language context hints describing what they offer, who may find it useful, and when it may be useful, as additional information for ranking advertisements across diverse user conversations. However, how to effectively construct these hints remains unclear. We formulate Context Hint Optimization (CHO) as the problem of constructing context hints to improve an advertisement's ranking under a given budget. Drawing on established marketing frameworks, we develop seven context hint generation strategies covering What, Who, and When, along with a Unified strategy that combines all seven dimensions. We introduce CHO-Bench and conduct over 1.19 million paired evaluations across five datasets using embedding-based and LLM-based rankers. Our results show that context hints improve advertisement rankings under the evaluated offline rankers. While individual strategies achieve similar average gains and Unified offers no consistent advantage, strategy differences become more pronounced under specific generation-ranking configurations, with embedding-based and LLM-based rankers favoring different information dimensions. Increasing the hint budget further improves rankings with diminishing marginal gains. These findings establish an offline benchmark for studying ad-side ranking optimization in LLM advertising and highlight opportunities for model-specific hint selection and budget-aware generation and aggregation.
