---
title: "VikingRAG: Accurate and Token-efficient Retrieval-augmented Generation over Structured Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.11390"
tags: ["VikingRAG", "结构化文档", "Token节省"]
---

# VikingRAG: Accurate and Token-efficient Retrieval-augmented Generation over Structured Documents

提出目录感知的RAG系统VikingRAG，复用多轮检索轨迹并自适应升级，精度持平SOTA而Token消耗降至5.1%-32.5%。

[阅读原文](https://arxiv.org/abs/2609.11390)

## 内容

arXiv:2609.11390v2 Announce Type: replace-cross
Abstract: State-of-the-art retrieval-augmented generation (RAG) methods exploit document structures to acquire sufficient evidence, but often incur substantial token costs. To reduce structural-context tokens without compromising high RAG accuracy, we present {\sf VikingRAG}, a directory-aware semantic data management system that tightly integrates semantic and structural access to support structural-context-efficient, evidence-gap-driven multi-round retrieval. To further reduce token overhead of multi-round interaction, we materialize agentic multi-round retrieval traces as experience edges, and reuse these edges for similar queries, avoiding repeated multi-round exploration. To additionally reduce token costs when agentic multi-round retrieval is unnecessary, we introduce an adaptive escalation strategy that answers from one-round experience-augmented retrieval when the evidence is sufficient, and invokes agentic multi-round retrieval only otherwise. Experiments on real datasets show that the base system {\sf VikingRAG} matches high accuracy of state-of-the-art methods while consuming only 11.6\%--51.9\% of their tokens. With retrieval-trace reuse and adaptive escalation, token costs drop to 5.1\%--32.5\% while maintaining competitive accuracy and practical document-storage performance, showing the utility of this work for emerging AI knowledge bases.
