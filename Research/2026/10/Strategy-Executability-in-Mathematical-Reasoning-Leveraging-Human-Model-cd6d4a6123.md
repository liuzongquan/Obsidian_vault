---
title: "Strategy Executability in Mathematical Reasoning: Leveraging Human-Model Differences for Effective Guidance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.22583"
tags: ["SSR", "策略检索", "数学推理"]
---

# Strategy Executability in Mathematical Reasoning: Leveraging Human-Model Differences for Effective Guidance

指出策略可用性与可执行性存在系统性脱节，提出选择性策略检索SSR，在AIME25提升最多13分、Apex提升5分。

[阅读原文](https://arxiv.org/abs/2602.22583)

## 内容

arXiv:2602.22583v2 Announce Type: replace
Abstract: Example-based guidance is widely used to improve mathematical reasoning at inference time, yet its effectiveness is highly unstable across problems and models-even when the guidance is correct and problem-relevant. We show that this instability arises from a previously underexplored gap between strategy usage-whether a reasoning strategy appears in successful solutions-and strategy executability-whether the strategy remains effective when instantiated as guidance for a target model. Through a controlled analysis of paired human-written and model-generated solutions, we identify a systematic dissociation between usage and executability: human- and model-derived strategies differ in structured, domain-dependent ways, leading to complementary strengths and consistent source-dependent reversals under guidance. Building on this diagnosis, we propose Selective Strategy Retrieval (SSR), a test-time framework that explicitly models executability by selectively retrieving and combining strategies using empirical, multi-route, source-aware signals. Across multiple mathematical reasoning benchmarks, SSR yields reliable and consistent improvements over direct solving, in-context learning, and single-source guidance, improving accuracy by up to $+13$ points on AIME25 and $+5$ points on Apex for compact reasoning models. Code and benchmark are publicly available at: https://github.com/lwd17/strategy-execute-pipeline.
