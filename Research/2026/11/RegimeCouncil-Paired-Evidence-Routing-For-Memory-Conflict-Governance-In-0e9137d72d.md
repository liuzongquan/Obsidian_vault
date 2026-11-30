---
title: "RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22113"
tags: ["RegimeCouncil", "记忆冲突", "长期记忆"]
---

# RegimeCouncil: Paired-Evidence Routing For Memory Conflict Governance In LLM Agents

提出轻量路由器RegimeCouncil，在事实局部与全库两顾问间依据延迟反馈在线仲裁，30个留出设置均优于固定共享范围，冲突情节提升5.2至7.3点。

[阅读原文](https://arxiv.org/abs/2611.22113)

## 内容

arXiv:2611.22113v4 Announce Type: replace
Abstract: A fundamental challenge in long-term LLM agent memory is not only storing and retrieving facts, but deciding how to use them when they conflict with a changing world. Facts often become stale without explicit deletion, so conflicts appear before the store is refreshed. Delayed feedback may show that using an outdated record hurt on one query, but not whether suppression should remain fact-local (confined to that fact) or become store-wide (making the agent more conservative elsewhere). Existing systems typically fix one sharing scope at design time, whereas the appropriate scope is unknown at decision time and must be inferred online from delayed outcomes. We formulate this online choice as memory conflict governance under hidden validity and delayed feedback, and propose RegimeCouncil, a lightweight router that arbitrates between a fact-local advisor and a store-wide advisor without retraining the LLM. Each memory-assisted response is scored against a no-memory anchor via off-path paired comparison or inverse-propensity estimation from executed actions alone: a local advisor tracks the queried fact, a global advisor pools recent outcomes across the store, and an asymmetric meta-governor defaults to the local advisor unless pooling yields a strictly positive recent utility margin. We prove that delayed outcomes escape the prompt-only regret floor, that neither fixed scope suffices alone, and that switching completes within bounded time under bounded feedback delay. Across LongMemEval, historical drift in TempLAMA and TAQA, delays up to 96 episodes, and sparse or bandit feedback with Qwen3-30B-A3B and GPT-4o, RegimeCouncil outperforms the stronger fixed scope in all 30 held-out settings, gaining 5.2-7.3 points on disagreement episodes and +27.9 points over standalone cold-start fallback under clustered shifts while reducing harmful stale-memory exposures at microsecond-level overhead.
