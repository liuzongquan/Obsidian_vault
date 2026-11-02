---
title: "Neuro-Symbolic Meta-Policies for Temporal Knowledge-Graph Memory under Partial Observability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18368"
tags: ["神经符号", "时序知识图谱", "部分可观测"]
---

# Neuro-Symbolic Meta-Policies for Temporal Knowledge-Graph Memory under Partial Observability

提出神经符号元策略，在部分可观测强化学习中学习选择符号记忆启发式，在RoomKG长时记忆任务上取得最佳留出性能。

[阅读原文](https://arxiv.org/abs/2607.18368)

## 内容

arXiv:2607.18368v5 Announce Type: replace
Abstract: Partially observable reinforcement learning requires deciding what to retain, retrieve, and forget over time. We introduce a neuro-symbolic meta-policy that learns which symbolic memory heuristic to apply at each decision point while keeping execution symbolic. Our setting uses temporal knowledge-graph memory in RoomKG, where hidden state and observations are represented as Resource Description Framework (RDF) graphs and memory is augmented with temporal RDF triple annotations. The model combines knowledge-graph encoding of memory contents with value heads for question answering, exploration, and forgetting, yielding a controller that is both adaptive and inspectable. This gives the work a direct Semantic Web grounding through RDF-based representation, annotation-compatible graph semantics, and graph-based symbolic operations over explicit memory state. On train/test room splits at long-term memory capacity of 512, the qualifier-aware StarE-GNN configuration achieves the best held-out performance among the compared symbolic, neural, and neuro-symbolic systems while preserving step-level traceability of memory-management decisions.
