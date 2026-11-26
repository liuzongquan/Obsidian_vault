---
title: "Engram: Multi-Stage Memory for Agentic Tuning of Heterogeneous Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28356"
tags: ["Engram", "跨会话记忆", "模型调优"]
---

# Engram: Multi-Stage Memory for Agentic Tuning of Heterogeneous Models

提出Engram多阶段记忆系统复用调优经验，两个广告模型上减少47%试验达同等效果。

[阅读原文](https://arxiv.org/abs/2611.28356)

## 内容

arXiv:2611.28356v2 Announce Type: replace
Abstract: Large language model (LLM) agents can now tune neural networks, yet without cross-session memory they spend costly trials rediscovering known lessons. Reuse is difficult because production models differ in architecture, training setup and inference budget. We present Engram, a memory system that links past trial outcomes with the hypotheses and rationale behind them and assesses whether this evidence applies to the current model. An online agent curates evidence at the decision points where it is needed: Initial Guidance supplies validated lessons at the start, Session Retrieval supplies related past sessions before each batch of hypotheses is generated, and Trial Candidate Review checks each trial candidate against matching past trials. Between sessions, an offline agent distills validated lessons, making the memory self-improving. On two ads models, Engram reaches the 32-trial result of a no-memory control with 47% fewer trials and also ends with a better model on average.
