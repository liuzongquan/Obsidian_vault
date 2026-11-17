---
title: "MINDSET: Energy-based Memory Evolution for Long Conversational Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.08586"
tags: ["MINDSET", "长期记忆", "LoCoMo"]
---

# MINDSET: Energy-based Memory Evolution for Long Conversational Agents

MINDSET以能量目标做本地记忆状态迁移，不调用LLM即在LoCoMo上取得最高答案F1。

[阅读原文](https://arxiv.org/abs/2610.08586)

## 内容

arXiv:2610.08586v3 Announce Type: replace
Abstract: Long-term conversational memory requires more than retrieving past dialogue. A system must determine whether new evidence replaces an existing fact, applies in a different context or represents an unresolved contradiction. We introduce MINDSET, a local memory controller that makes these decisions without any LLM calls. It preserves original dialogue episodes and organizes them into provenance-linked, versioned schemas. For each incoming episode, a feasibility-constrained energy objective governs four possible transitions: reinforcement, supersession, contextual branching and new-schema creation. Stability rules prevent isolated conflicts from prematurely displacing established states while version links preserve access to historical evidence. At inference time, retrieval follows these structures back to original dialogue. On a frozen 700-question LoCoMo subset, MINDSET achieves the highest observed answer F1 among six evaluated systems and significantly improves retrieval ranking. Without retuning, it achieves the highest judge accuracy on LongMemEval knowledge-update cases, compared with the other baselines evaluated. Additional experiments with GLM-4.7 and Gemma-4-31B demonstrate compatibility across answer backbones. These results support explicit, non-generative memory-state control as an effective approach to address evolving conversational knowledge.
