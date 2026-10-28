---
title: "An Incremental Knowledge-Graph Learner Digital Twin for Evidence-Grounded Early Warning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36820"
tags: ["学习分析", "知识图谱", "数字孪生"]
---

# An Incremental Knowledge-Graph Learner Digital Twin for Evidence-Grounded Early Warning

提出增量式学习者数字孪生知识图谱，使预警结果可追溯到特征归因与原始学习记录。

[阅读原文](https://arxiv.org/abs/2610.36820)

## 内容

arXiv:2610.36820v1 Announce Type: new
Abstract: Early-warning models in learning analytics can identify learners at risk of failure or withdrawal, but the resulting alerts are often only weakly connected to inspectable learning evidence. A risk score may indicate that intervention is needed without showing which traces, assessment events, or temporal patterns justify the alert. This paper introduces an incremental Learner Digital Twin for evidence-grounded early warning, implemented as a lightweight knowledge graph. The twin is updated at temporal checkpoints by replaying learning traces and assessment records, and it serves both as a feature-extraction substrate and as an explanation-grounding substrate. Predictive features are derived through graph-mediated queries, while features, attributions, alerts, evidence items, and raw records are represented as queryable graph entities. The framework is instantiated and evaluated on a public learning-analytics benchmark under a temporal protocol. The results show that graph-mediated feature extraction preserves the predictive behavior of equivalent raw-table features across model families and checkpoints. Generated alerts are materialized as evidence chains linking risk decisions to feature attributions, evidence items, and raw platform records. The study shows that early-warning prediction can be routed through a semantic and provenance-aware representation while preserving predictive performance and adding traceability, verifiability, and evidence-grounded explanation.
