---
title: "WMIP: A Working-Memory-Inspired Programmable Probe of Cumulative State Tracking in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.27343"
tags: ["WMIP", "状态追踪", "LLM评测"]
---

# WMIP: A Working-Memory-Inspired Programmable Probe of Cumulative State Tracking in Large Language Models

提出工作记忆启发的累积状态追踪探针，18个模型核心项准确率仅31.7%，50次更新以上均不足10%。

[阅读原文](https://arxiv.org/abs/2603.27343)

## 内容

arXiv:2603.27343v3 Announce Type: cross
Abstract: Human working memory lets people maintain and update information. Large language models (LLMs) face a related demand when tracking updates within a single prompt without writing out intermediate states, yet existing tests differ in their constraints on written steps. We introduce a working-memory-inspired probe of cumulative state tracking with program-computed answers, 3 to 100 updates, and final-state, intermediate-state, or multi-target queries. It compares protocols on identical items. Across 18 LLMs, accuracy is 84.9% on single-step arithmetic but 31.7% on core items requiring one number after three to seven updates. From 50 updates on, no model exceeds 10% accuracy. Core accuracy reaches 88.0% under a larger budget and instructions to write steps and place the answer on the last line, mainly due to the instruction changes rather than the budget. Core accuracy also correlates positively with public Berkeley Function Calling Leaderboard scores. These findings show that strong single-step arithmetic does not ensure reliable cumulative tracking and that output protocols substantially change measured accuracy. We release the generator, items, scoring code, and responses for reproducible comparisons across depths, query types, and protocols.
