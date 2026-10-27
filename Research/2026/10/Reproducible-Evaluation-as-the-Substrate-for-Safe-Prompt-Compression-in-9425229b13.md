---
title: "Reproducible Evaluation as the Substrate for Safe Prompt Compression in Production Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31972"
tags: ["提示压缩", "可复现评估", "GEPA"]
---

# Reproducible Evaluation as the Substrate for Safe Prompt Compression in Production Agents

论文提出面向生产对话 Agent 的可复现离线评估 harness 并作为提示优化适应度，在正确性闸门下压缩 3.5-7.6% 提示量。

[阅读原文](https://arxiv.org/abs/2610.31972)

## 内容

arXiv:2610.31972v1 Announce Type: new
Abstract: Evaluating conversational agents that act on live, mutable enterprise data is hard: replayed sessions drift as backend state changes, and a benchmark built today can silently go stale as the data it describes moves on. We present an offline evaluation harness for a production conversational agent that stays reproducible despite the live data it operates on changing, and that can be regenerated on demand once it goes stale. We then use this harness as the fitness function for GEPA-based prompt optimization under a correctness gate that guards against reward hacking. Applied to a production merchant-facing agent, correctness-gated compression shrinks the agent's full prompt surface by 3.5-7.6% without regressing held-out task correctness, consistently across three independent subject-model families, and for one, correctness measurably improves.
