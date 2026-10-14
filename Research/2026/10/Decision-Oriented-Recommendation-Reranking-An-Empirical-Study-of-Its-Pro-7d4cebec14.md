---
title: "Decision-Oriented Recommendation Reranking: An Empirical Study of Its Promise and Limitations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.40241"
tags: ["推荐重排序", "决策系统", "效率对比"]
---

# Decision-Oriented Recommendation Reranking: An Empirical Study of Its Promise and Limitations

实证比较TypeSafe Jev与OpenAI Decisions两类决策系统在推荐重排序中的推荐效果、候选顺序鲁棒性与效率。

[阅读原文](https://arxiv.org/abs/2609.40241)

## 内容

arXiv:2609.40241v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) have shown promise for recommendation reranking, but their use introduces an important trade-off between recommendation quality and serving efficiency. We investigate whether decision-oriented systems provide a useful alternative when the reranking task is fundamentally a structured choice among predefined candidate items. Specifically, we conduct a controlled empirical study of two decision-oriented systems, TypeSafe Jev and OpenAI Decisions, for recommendation reranking. Across three Amazon Reviews domains and four candidate-set sizes, we compare these systems against recommendation-specific models and pointwise and listwise LLM-based rerankers, systematically evaluating recommendation effectiveness, candidate-order robustness, and efficiency and scalability. Our results reveal that Jev frequently achieves a favorable quality--latency trade-off, offering competitive recommendation effectiveness at substantially lower observed latency than stronger LLM-based alternatives. Overall, our findings suggest that specialization for decision-making does not inherently guarantee superior recommendation quality or robustness. Instead, the practical value of decision-oriented inference depends on implementation-specific characteristics and application requirements. These findings motivate further investigation of decision-oriented systems for recommendation and other ranking tasks with structured output spaces.
