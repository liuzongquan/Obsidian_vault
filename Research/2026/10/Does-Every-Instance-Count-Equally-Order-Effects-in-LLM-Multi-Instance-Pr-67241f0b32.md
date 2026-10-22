---
title: "Does Every Instance Count Equally? Order Effects in LLM Multi-Instance Processing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29057"
tags: ["多实例处理", "顺序偏差", "LLM评测"]
---

# Does Every Instance Count Equally? Order Effects in LLM Multi-Instance Processing

研究LLM多实例处理的顺序效应，最佳与最差顺序准确率可差约90个百分点。

[阅读原文](https://arxiv.org/abs/2610.29057)

## 内容

arXiv:2610.29057v1 Announce Type: new
Abstract: Users increasingly rely on large language models (LLMs) to analyse collections of independent inputs, such as product reviews or social media posts, and return a single aggregated answer. This setting requires multi-instance processing (MIP), where a model combines information from multiple instances into one prediction. We study a task in which the model must infer a binary label for each instance, and identify the most frequent label among the full instance set. The correct answer should be invariant to instance order. By evaluating fifteen LLMs across five datasets and seven instance order patterns, with each instance set held fixed across patterns, we find substantial order sensitivity. Accuracy can differ by about 90 percentage points between the best and worst order patterns, with models generally more accurate when majority-label instances appear at the start than when they appear in the middle or at the end. For subsets of models, available reasoning traces and gradient-based attribution reveal uneven emphasis across positions. Traces disproportionately mention early instances, while attribution scores are generally higher near the beginning and end than in the middle. These results show that instance order can systematically bias aggregated predictions, highlighting the need to evaluate MIP across different input arrangements.
