---
title: "Rewarding Efficient Reasoning Improves Abstention on Underspecified Tasks in Reasoning Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.20846"
tags: ["弃答", "GRPO", "高效推理"]
---

# Rewarding Efficient Reasoning Improves Abstention on Underspecified Tasks in Reasoning Models

提出鼓励高效推理的GRPO奖励，弃答表现平均提升14.7%，CoT缩短44%。

[阅读原文](https://arxiv.org/abs/2609.20846)

## 内容

arXiv:2609.20846v2 Announce Type: replace
Abstract: While modern large reasoning models (LRMs) excel at providing correct answers in many tasks, we provide additional evidence that they often struggle with a critical capability: knowing when to abstain from answering. We analyze this gap by comparing LRM behavior to results from an exploratory human study, revealing that human reasoning effort on unanswerable tasks isn't different from answerable tasks, whereas LRMs waste computational resources by generating longer Chains of Thought (CoTs) on unanswerable than on answerable prompts. To overcome this inefficiency, we take inspiration from a resource-rational perspective on human cognition and introduce a novel GRPO reward that encourages efficient reasoning about whether the task contains all the information needed to solve it. Fine-tuning several 4B and an 8B LRM with this reward leads to human-like abstention performance gains (+14.7% on average) while retaining answering capabilities and boosting the models' efficiency (44% shorter CoTs on average).
