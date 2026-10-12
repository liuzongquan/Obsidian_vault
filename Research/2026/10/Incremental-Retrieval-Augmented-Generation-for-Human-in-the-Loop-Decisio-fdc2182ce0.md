---
title: "Incremental Retrieval-Augmented Generation for Human-in-the-Loop Decision Support"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12666"
tags: ["iRAG", "人机协同", "决策支持"]
---

# Incremental Retrieval-Augmented Generation for Human-in-the-Loop Decision Support

提出增量RAG系统iRAG，知识库从空逐步由人工决策填充，在40%漂移下降低最终决策误差。

[阅读原文](https://arxiv.org/abs/2610.12666)

## 内容

arXiv:2610.12666v1 Announce Type: cross
Abstract: We introduce iRAG, a human-in-the-loop decision-support system combining Retrieval-Augmented Generation (RAG) with Hybrid Decision-Making. Unlike conventional RAG systems, relying on static Knowledge Bases (KBs), our proposal addresses settings where the KB is initially empty and is progressively populated through human decisions. The system stores previous decisions as retrievable precedents and moves from silent observation to evidence-grounded contestation and, finally, to autonomous handling with abstention. Against an independent baseline, iRAG matches final-decision error under 10% drift without retrieval decay and reduces it under 40% drift across all configurations. Retrieval decay improves performance on changed knowledge while increasing error on stable knowledge, evidencing a stability--plasticity trade-off rather than a general advantage. Human oversight is an architectural provision of the workflow; its usability with real human users remains to be evaluated.
