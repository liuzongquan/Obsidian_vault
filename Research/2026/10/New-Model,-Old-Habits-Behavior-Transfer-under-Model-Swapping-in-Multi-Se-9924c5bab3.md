---
title: "New Model, Old Habits: Behavior Transfer under Model Swapping in Multi-Session LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19712"
tags: ["行为迁移", "多会话智能体", "DASH"]
---

# New Model, Old Habits: Behavior Transfer under Model Swapping in Multi-Session LLM Agents

发现多会话LLM智能体切换模型会继承历史模型行为，提出DASH摘要缓解。

[阅读原文](https://arxiv.org/abs/2610.19712)

## 内容

arXiv:2610.19712v1 Announce Type: cross
Abstract: Multi-session agents can switch between LLMs to balance performance and inference cost. Such switches require transferring a history for continuity, yet their effects on the recipient remain underexplored. Through controlled experiments with multi-session tasks, we uncover behavior transfer: recipients tend to adopt reasoning and action patterns from the models that generated their histories. This effect is most evident with raw-history transfer but is substantially reduced by summarization. Based on these findings, we propose Direction- and Authorship-aware Summarization of History (DASH) that preserves stronger-model behavior while minimizing weak-to-strong transfer via summarization. Experiments with repeated swaps show that DASH outperforms raw-history transfer and naive summarization baselines. These results suggest that effective multi-model orchestration requires considering not only which model to use, but also which behavioral patterns to carry forward.
