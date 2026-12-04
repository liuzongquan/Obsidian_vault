---
title: "The price of knowing how a network computes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08469"
tags: ["机制可解释性", "信息距离", "认证成本"]
---

# The price of knowing how a network computes

提出以到最近反例机制的信息距离决定机制主张可否认证及成本，并在76亿参数模型上验证。

[阅读原文](https://arxiv.org/abs/2611.08469)

## 内容

arXiv:2611.08469v3 Announce Type: replace-cross
Abstract: Whether an artificial neural network is safe, correctly explained or conscious depends on how it computes, not only on what it outputs. Such claims are tested by intervening on internal components, but no theory says which a finite experiment can establish, or at what cost. Here we show that one quantity decides both: the information distance from the mechanism to the nearest mechanism that would falsify the claim. A claim can be certified exactly when this distance is positive, at a price inversely proportional to it, which adaptive experiments approach. Behavior can carry no evidence at all, and quantities that select one thing and report another, such as integrated information or a circuit, have cliffs beside which the price diverges whatever the margin. Median certificate costs are within a factor of 20 of this price across networks, including ten training runs of a language model whose comparably accurate networks implement one task with one, two or at least three attention heads; plug-in estimates from 100 prompts assert near-threshold false claims 38% of the time. In language models of up to 7.6 billion parameters, 220 of 223 audited claims about circuits, and a refusal mechanism, were certified live, nine in ten within the cost range predicted beforehand. What an experiment can reveal about mechanism can thus be predicted and budgeted before it is run.
