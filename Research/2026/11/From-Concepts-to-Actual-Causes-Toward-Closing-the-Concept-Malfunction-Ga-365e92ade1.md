---
title: "From Concepts to Actual Causes: Toward Closing the Concept-Malfunction Gap in Robot Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00155"
tags: ["机制可解释性", "机器人基础模型", "故障归因"]
---

# From Concepts to Actual Causes: Toward Closing the Concept-Malfunction Gap in Robot Foundation Models

以实际因果框架形式化机器人基础模型故障隔离查询，指出当前机制可解释性方法的不足。

[阅读原文](https://arxiv.org/abs/2611.00155)

## 内容

arXiv:2611.00155v1 Announce Type: cross
Abstract: Post-incident analysis of a robot foundation model poses a singular causal question: which internal components caused this failure, and to what degree? Mechanistic interpretability (MI), however, establishes general causal claims by decoding the concepts a policy has learned, yet knowing which concepts are encoded is insufficient for identifying the actual cause of a specific incident. In this position paper, we analyze this concept-malfunction gap by posing fault isolation in the framework of actual causality. Specifically, we formalize a fault-isolation query as a tuple of intervened internal components, counterfactual values, contingencies, and read-outs, and lay out conditions for it to be well-specified. Through this lens, we identify shortcomings of current MI approaches: they assume fixed contingencies and read out only immediate effects, letting backups obscure actual causes. We demonstrate on a toy example that these shortcomings can lead to conflicting verdicts. Lastly, based on the well-specification conditions, we outline four open research tasks toward closing the gap.
