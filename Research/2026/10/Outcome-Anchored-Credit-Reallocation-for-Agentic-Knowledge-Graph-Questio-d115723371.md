---
title: "Outcome-Anchored Credit Reallocation for Agentic Knowledge Graph Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25384"
tags: ["OACR", "KGQA", "信用重分配"]
---

# Outcome-Anchored Credit Reallocation for Agentic Knowledge Graph Question Answering

提出OACR用KG状态结果模型重分配令牌级信用，提升知识图谱问答并减少推理调用。

[阅读原文](https://arxiv.org/abs/2610.25384)

## 内容

arXiv:2610.25384v1 Announce Type: cross
Abstract: Agentic knowledge graph question answering (KGQA) requires large language models (LLMs) to solve complex questions through multi-turn interactions with a knowledge graph (KG). Outcome-supervised reinforcement learning derives verifiable outcome rewards from final answers but uniformly assigns each rollout's outcome-level advantage to all policy-generated tokens, creating a trajectory-to-operation mismatch since KG operations within a rollout can have varying effects on the search process and final answer. To address this, we propose Outcome-Anchored Credit Reallocation (OACR), which employs a training-only KG-state outcome model to estimate outcome-reward changes between adjacent KG search states and converts them into operation credit, from which token-wise weights are derived. These multiplicative weights reallocate token-level update magnitudes while preserving the sign of the outcome-level advantage at every generated token. Across three benchmarks, OACR achieves stronger overall performance than existing KGQA methods while using fewer inference-time LLM calls and tokens.
