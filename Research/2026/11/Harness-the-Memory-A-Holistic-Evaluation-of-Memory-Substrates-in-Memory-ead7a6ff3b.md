---
title: "Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.15008"
tags: ["记忆基底", "LLM Agent", "评测套件"]
---

# Harness the Memory: A Holistic Evaluation of Memory Substrates in Memory Agents

系统评测11种记忆基底与26项指标，发现不同检索与存储策略在不同任务区间各有优劣。

[阅读原文](https://arxiv.org/abs/2608.15008)

## 内容

arXiv:2608.15008v2 Announce Type: replace
Abstract: Memory is becoming core infrastructure for long-horizon LLM agents, yet existing evaluations offer limited guidance on which memory substrate, namely the underlying medium in which memory is represented and stored, should be used under different operating regimes. We introduce a unified suite of 26 performance and efficiency metrics, including auxiliary-LLM costs attributed to the write, read, and management stages, and apply it identically to 11 memory methods in a controlled harness that varies only the memory substrate. The methods cover dense and sparse indices, text records, structural stores, hierarchical stores, refinement-based memories, parametric updates, and activation-compatible context mechanisms, and we evaluate them with three backbone models on four benchmark suites spanning user-centric question answering and agent-centric decision-making. Our results show that no single substrate consistently dominates: broad retrieval benefits long-context factual QA, while excessive retrieval can harm sequential decision-making by shifting attention away from action-critical context. Scalability introduces a further routing axis, as substrates that perform well at moderate history lengths can become costly or brittle at longer horizons. These regime-dependent reversals make substrate selection a design axis. Choosing a substrate per observable operating regime improves over the best fixed substrate on our benchmarks, while query-level routing leaves most of the oracle headroom open. The findings provide empirical guidance for designing efficient, reliable, and regime-aware long-term memory for LLM agents.
