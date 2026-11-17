---
title: "GT-FENG: General Theory of Factual Evaluation and Normative Grounding in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18279"
tags: ["GT-FENG", "事实评估", "规范性依据"]
---

# GT-FENG: General Theory of Factual Evaluation and Normative Grounding in Language Models

论文提出统一上下文/时间正确性与规则错误归因的评估框架GT-FENG，并开源Python包gtfeng。

[阅读原文](https://arxiv.org/abs/2611.18279)

## 内容

arXiv:2611.18279v2 Announce Type: replace
Abstract: Whether a language model's answer is correct often depends on context: the same value can be right under one jurisdiction, date, or legal definition and wrong under another. We introduce GT-FENG (General Theory of Factual Evaluation and Normative Grounding), the first general framework to unify contextual/temporal correctness and rule-based error attribution across law, policy, and other rule-governed domains. GT-FENG checks answers against the applicable rules and identifies documented rules that match incorrect answers. It shows that when multiple rules give the same value, the answer alone cannot tell which rule the model used. In Medicaid income-limit answers from two models, documenting the asked state's own records reduces the number of wrong answers that match only other states' values by 68-78%, and more than half of stable wrong answers then match two or more documented sources. GT-FENG provides a foundation for evaluating language models in rule-governed domains and for future benchmarks and evaluation toolkits. We release GT-FENG as an open-source Python package, gtfeng.
