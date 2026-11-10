---
title: "TrajWiki: Source-Grounded Memory Trajectories for Long-Horizon Dialogue Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00967"
tags: ["TrajWiki", "记忆轨迹", "长程对话"]
---

# TrajWiki: Source-Grounded Memory Trajectories for Long-Horizon Dialogue Agents

提出TrajWiki，以来源可溯的记忆演化轨迹与Memory Wiki层级检索支撑长程对话，在LoCoMo与MedMT上提升表现并可诊断。

[阅读原文](https://arxiv.org/abs/2608.00967)

## 内容

arXiv:2608.00967v2 Announce Type: replace
Abstract: Large language model agents have shown strong capabilities in generating coherent and contextually appropriate responses, yet robust long-horizon dialogue remains limited by the lack of external memory that is traceable, updatable, and diagnostically transparent. Existing memory-augmented agents often store memories as isolated records or overwritable states, making it difficult to preserve how information originates, evolves, conflicts, or becomes obsolete over time. We propose \textbf{TrajWiki}, a trajectory-based memory framework for long-horizon conversational agents. Instead of treating memory as static entries, TrajWiki represents each memory as a source-grounded evolution trajectory, maintained through immutable episodic snapshots and claim-level operations such as \texttt{ADD}, \texttt{REVISE}, and \texttt{DEPRECATE}. To reduce fragmentation and retrieval cost, TrajWiki further introduces \textbf{Memory Wiki}, a persistent intermediate layer that incrementally compiles dialogue history into structured and interlinked wiki pages capturing salient entities, events, quantities, topics, and conflicts. At inference time, queries are routed hierarchically from relevant wiki pages to linked memory trajectories, then to corresponding snapshots and source messages for evidence-grounded answer synthesis. Experiments on LoCoMo and MedMT show that TrajWiki improves long-horizon dialogue performance across both open-source and closed-source LLM backbones, while providing greater interpretability and diagnostic visibility into memory evolution, retrieval failures, and answer generation.
