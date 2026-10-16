---
title: "STRATA: Self-Maintaining Structured Experience Graphs for Self-Evolving Language Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19386"
tags: ["STRATA", "经验图", "自演化Agent"]
---

# STRATA: Self-Maintaining Structured Experience Graphs for Self-Evolving Language Agents

提出三层结构化自维护经验图 STRATA，在四个交互基准上取得最佳平均分且延迟与步数最低。

[阅读原文](https://arxiv.org/abs/2610.19386)

## 内容

arXiv:2610.19386v1 Announce Type: new
Abstract: Large language model (LLM) agents can self-evolve at test time by accumulating experience: retrieving relevant memories before acting and writing new lessons back afterwards. Yet most are single-level: trajectories, distilled workflows and reasoning items all land in one undifferentiated pool indexed by embedding similarity, with no typed abstraction hierarchy. They never forget or deduplicate, and are prone to negative transfer, where a superficially similar but directionally opposite experience is recalled and its concrete steps are copied verbatim, actively harming the agent. We introduce STRATA, a structured, outcome-grounded, self-maintaining memory that organizes experience into a three-layer graph of atomic skills and code snippets, task workflows and generalized meta-frameworks, connected by typed edges. STRATA maintains itself through five mechanisms sharing one similarity geometry: a multi-dimensional similarity that scores retrieval by operation and target; a typed reflector crystallizing procedures from successes and pitfalls from failures; community detection that induces meta-frameworks; pressure-triggered garbage collection with articulation-point protection; and contrast edges that flag confusable, direction-opposite experiences. Across four interactive benchmarks (AppWorld, WebArena, ALFWorld, ScienceWorld), two frozen backbones and seven baselines, STRATA attains the best average score while simultaneously using the lowest latency and fewest environment steps of any memory-augmented method, and 44% fewer lines of injected memory than the most context-hungry baseline. We isolate two failure modes of prior memories: single-level memory degrades sharply as the task set grows, and single-level concrete memories suffer catastrophic negative transfer, which contrast edges repair, lifting ScienceWorld from 78.7 to 96.7 within the same system.
