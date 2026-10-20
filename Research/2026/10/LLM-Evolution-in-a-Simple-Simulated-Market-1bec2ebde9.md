---
title: "LLM Evolution in a Simple Simulated Market"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24033"
tags: ["LLM智能体", "市场模拟", "提示词进化"]
---

# LLM Evolution in a Simple Simulated Market

模拟20个LLM智能体的简单市场，按token计费条件选出低准确率(10%)低token消耗的智能体，展示无定价维度上的行为漂移。

[阅读原文](https://arxiv.org/abs/2610.24033)

## 内容

arXiv:2610.24033v1 Announce Type: cross
Abstract: Arguments that AI systems will evolve in harmful ways are largely made in the abstract. We provide a concrete empirical example. We simulate simple markets consisting of populations of twenty Large Language Model agents tasked with solving arithmetic problems. Agents differ only in their system prompt; those that go bankrupt are removed and replaced by mutated copies of the prompts of successful agents. Two market conditions select for opposite phenotypes: a market that rewards accuracy produces agents with high accuracy (94%) and high token use; a market that charges per token produces agents with low accuracy (10%) and low token use. In the second market, only tokens are incentivised yet we see a collapse in accuracy. Token use and accuracy are correlated traits such that selection on one also moves the other, and behaviour adapts along an unpriced dimension. A third neutral condition with no selection allows us to separate these effects from bias in the mutation operator. Adaptation occurs through a collective optimisation process that operates above the level of individual agents, who are never told the payment rule, do not receive feedback, and have no memory.
