---
title: "Conflict-Aware Multi-Agent Reasoning via Signed Graph Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.19418"
tags: ["多智能体推理", "符号图", "SIGMA"]
---

# Conflict-Aware Multi-Agent Reasoning via Signed Graph Modeling

提出SIGMA，用符号图区分支持、矛盾与不确定关系做多智能体推理，六个基准优于现有方法。

[阅读原文](https://arxiv.org/abs/2605.19418)

## 内容

arXiv:2605.19418v2 Announce Type: replace
Abstract: LLM-based multi-agent systems (MAS) seek to improve reasoning by combining diverse perspectives from multiple agents. However, aggregation may overlook supportive, contradictory, and uncertain relations among their responses. As a result, useful dissent can be suppressed, allowing an incorrect majority to dominate the final decision. We introduce SIGMA, a novel Signed Graph-informed Multi-Agent reasoning framework that distinguishes support, contradiction, and uncertainty among responses from black-box LLM agents. SIGMA constructs a signed evidence graph, reassesses disputed relations, and forms reasoning communities while preserving distinct evidence. It then conducts bounded cross-examination between community representatives and adjudicates their evidence without treating community size as a proxy for correctness. Extensive experiments on six benchmark datasets, across multiple LLM backbones and diverse multi-agent configurations, demonstrate that SIGMA consistently outperforms state-of-the-art baselines, achieving notable gains in both accuracy and conflict-resilient performance.
