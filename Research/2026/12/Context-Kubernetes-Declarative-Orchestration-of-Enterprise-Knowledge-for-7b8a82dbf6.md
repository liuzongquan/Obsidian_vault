---
title: "Context Kubernetes: Declarative Orchestration of Enterprise Knowledge for Agentic AI Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11623"
tags: ["Context Kubernetes", "Agent知识治理", "权限模型"]
---

# Context Kubernetes: Declarative Orchestration of Enterprise Knowledge for Agentic AI Systems

提出Context Kubernetes架构，用声明式清单治理企业知识向Agent的分发，原型评测显示权限标签质量决定泄漏风险。

[阅读原文](https://arxiv.org/abs/2604.11623)

## 内容

arXiv:2604.11623v4 Announce Type: replace
Abstract: Context Kubernetes is an architecture for governing how organizational knowledge reaches AI agents. It adapts the declarative manifest and reconciliation loop of container orchestration and adds a permission model in which an agent's authority is a strict subset of its user's and high-risk actions need approval over a channel the agent cannot read or write. We implement it as a 3,711-line Python prototype and evaluate it on a synthetic corpus of eight documents. In our own first evaluation, the connectors stamped every file with their own role labels, so the governed pipeline sent HR and finance content to a sales agent in most queries while every permission check passed. With correct labels, the governed pipeline and a plain access-control filter both deliver no out-of-role content, by construction. At equal output size, the filter reaches more of the queries the agent may answer (116 of 134, against 105) at the same pooled precision, so on this corpus intent routing adds little. In five attack scenarios, per-agent approval tiers can gate an action that the user's role allows. Access control is only as good as its labels, and leakage must be tested end to end.
