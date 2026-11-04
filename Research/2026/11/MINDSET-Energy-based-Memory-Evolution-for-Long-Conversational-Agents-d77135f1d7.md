---
title: "MINDSET: Energy-based Memory Evolution for Long Conversational Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.08586"
tags: ["MINDSET", "对话记忆", "记忆状态"]
---

# MINDSET: Energy-based Memory Evolution for Long Conversational Agents

提出基于能量评分的记忆控制器MINDSET，用显式状态转移处理对话知识更新，LoCoMo上F1最高。

[阅读原文](https://arxiv.org/abs/2610.08586)

## 内容

arXiv:2610.08586v2 Announce Type: replace
Abstract: In conversational memory, a later statement may replace an earlier fact, describe a different context, or be an isolated contradiction. Thus, agentic memory must track what changed over time without erasing what was true before. We introduce MINDSET, a memory controller that makes this distinction through explicit state transitions. It preserves original dialogue episodes and organizes them into versioned schemas. For each new episode, it chooses whether to reinforce a schema, supersede its current state, create a contextual branch, or start a new schema. A local energy score balances coherence, contradiction, historical preservation and fragmentation. Stability rules prevent isolated conflicts from immediately replacing established memory. On a frozen 700-question LoCoMo subset, MINDSET achieves the highest observed answer F1 among six evaluated systems and significantly improves retrieval ranking over LightMem. Without retuning, it obtains 69.23% judge accuracy on all LongMemEval knowledge-update cases, compared with 64.10% for Vector RAG. Two additional answer model backbones using Gemma-4-31B and GLM-4.7 provide further qualified evidence of generalization. These findings support explicit memory-state management as a useful approach to changing conversational knowledge.
