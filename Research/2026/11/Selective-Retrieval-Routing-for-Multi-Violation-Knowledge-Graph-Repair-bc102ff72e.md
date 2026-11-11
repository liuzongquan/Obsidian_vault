---
title: "Selective Retrieval Routing for Multi-Violation Knowledge Graph Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07342"
tags: ["知识图谱修复", "检索路由", "LLM修复Agent"]
---

# Selective Retrieval Routing for Multi-Violation Knowledge Graph Repair

提出选择性检索路由框架，由路由器决定修复Agent何时调用外部证据，六套评测优于全开或全关。

[阅读原文](https://arxiv.org/abs/2611.07342)

## 内容

arXiv:2611.07342v2 Announce Type: replace-cross
Abstract: Knowledge graphs often contain missing or inconsistent facts that undermine the applications built on them. Schema validation detects such violations but does not identify which of several valid repairs recovers the intended graph. External corpora can supply the evidence needed to identify the intended repair, but retrieving from them is costly and not always successful. We propose a framework for selective retrieval in iterative graph repair. An LLM repair agent explores and edits the graph, while a router controls its access to a researcher agent that retrieves external evidence. We extend a violation-injection framework to generate cases with multiple compatible violations and known reference repairs. The agent's repair outcomes on these cases provide supervision for training the deployment-specific router. On two building-automation datasets, researcher access improves repairs for some violations and degrades them for others, with effects differing across deployments. The router uses fewer repair-time tokens than always enabling access in all six evaluation suites. It achieves higher repair $F\_1$ than always disabling access in five of six suites.
