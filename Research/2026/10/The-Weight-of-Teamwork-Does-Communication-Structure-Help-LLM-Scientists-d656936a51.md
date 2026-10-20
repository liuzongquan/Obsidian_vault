---
title: "The Weight of Teamwork: Does Communication Structure Help LLM Scientists Search for Scientific Laws?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24131"
tags: ["符号回归", "通信拓扑", "LLM团队"]
---

# The Weight of Teamwork: Does Communication Structure Help LLM Scientists Search for Scientific Laws?

以符号回归比较不同通信结构与更新时序的LLM团队，发现分散调用预算增益最大，拓扑排序依赖选择规则不稳健。

[阅读原文](https://arxiv.org/abs/2610.24131)

## 内容

arXiv:2610.24131v1 Announce Type: cross
Abstract: Team performance is often reported as one delivered score, even though that score is produced in two stages: a system generates candidate answers and a selection rule returns one of them. We use symbolic regression as an observable scientific-search setting and compare fixed-budget LLM teams that differ in peer visibility and update timing, evaluating both their frozen candidate archives and the expressions selected from those archives. Distributing the call budget across more independent trajectories produced the largest measured gain, improving mean held-out fitting score Q by 0.70 at the widest tested allocation. Under a common archive-wide selector, the implemented Ring policy reduced mean Q by 0.33 relative to Independent, while Star and Complete remained unresolved. Holding the generated archives fixed, changing the delivery rule changed the measured architecture gaps, including the sign of the Complete point estimate. These results support reporting candidate generation and final selection as separate endpoints. They do not identify a communication mechanism or a universally preferred topology; rather, they show that an architecture ranking is not identified by communication structure alone when the rule that returns the final answer is left unspecified.
