---
title: "Decision Context: Persistent Behavioral Learning for AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08644"
tags: ["forge_dc", "行为记忆", "DC-Bench"]
---

# Decision Context: Persistent Behavioral Learning for AI Agents

论文提出 Forge Decision Context，把人类纠正编译为规则注入决策点，在 DC-Bench 上合规率从 55% 升至 95%，每次查询注入 token 少约十倍。

[阅读原文](https://arxiv.org/abs/2611.08644)

## 内容

arXiv:2611.08644v1 Announce Type: new
Abstract: LLM agents do not learn from corrections across sessions. A user fixes the same mistake at the start of every conversation. Existing agent memory systems primarily handle facts, such as preferences, entities, and conversational history, rather than procedural knowledge.
We present Forge Decision Context (forge\_dc), a system that captures behavioral signals from human corrections and self-assessed tool-call failures, compiles them into imperative RULE directives, and injects them at the decision points where they apply. We evaluate forge\_dc alongside four predecessor approaches on DC-Bench, a new benchmark of 71 scenarios across nine behavioral dimensions, built from real executed agent traces in a deterministic mocked-tool environment. forge\_dc reaches 95% compliance, up from 55% with naive retrieval, while injecting approximately 10 times fewer tokens per query.
Across the five-stage progression, the strongest systems represent behavioral memory as explicit directives and deliver it at the decision points where it applies. The results identify representation, activation, and placement as central design choices for persistent behavioral learning.
