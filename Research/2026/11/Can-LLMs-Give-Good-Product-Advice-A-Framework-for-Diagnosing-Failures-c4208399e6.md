---
title: "Can LLMs Give Good Product Advice? A Framework for Diagnosing Failures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20734"
tags: ["产品建议", "失败诊断", "推荐评估"]
---

# Can LLMs Give Good Product Advice? A Framework for Diagnosing Failures

论文提出产品建议诊断框架，拆分需求、假设、候选生成与选择，含19种失败模式。

[阅读原文](https://arxiv.org/abs/2611.20734)

## 内容

arXiv:2611.20734v1 Announce Type: new
Abstract: Evaluating product advice from a language model requires assessing whether the recommendation meets the user's needs and identifying where the model falls short when it does not. However, matching a product mentioned in an online reply cannot answer either question on its own: several products may be suitable, and the recorded answer may itself be poor advice. When shown a community-listed alternative alongside their own sampled car recommendation, six models prefer the alternative in 1.9 to 6.5 percent of eligible disagreements, consistently across both source-blind presentation orders. We propose a diagnostic framework that separates the user's stated needs, the model's added assumptions, candidate generation, filtering, and final choice, with 19 possible failure modes and the evidence needed to assess them. We apply this framework to product-advice data and to a separate product-selection task with externally assigned relevance labels. The experiments distinguish naming a community-listed product from selecting it and show how answer extraction and candidate-list construction affect the outcome.
