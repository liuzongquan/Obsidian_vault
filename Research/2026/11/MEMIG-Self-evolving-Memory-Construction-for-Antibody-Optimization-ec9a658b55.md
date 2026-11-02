---
title: "MEMIG: Self-evolving Memory Construction for Antibody Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41245"
tags: ["MEMIG", "抗体优化", "智能体记忆"]
---

# MEMIG: Self-evolving Memory Construction for Antibody Optimization

提出MEMIG把智能体记忆构建为可索引、定量且结构化的抗体优化经验，多数硅内优化任务中提升表现。

[阅读原文](https://arxiv.org/abs/2610.41245)

## 内容

arXiv:2610.41245v1 Announce Type: new
Abstract: Memory has become central to self-evolving LLM agents, which store and retrieve experience from past rollouts to guide future decisions. Existing systems represent this experience as free-form natural language and maintain it by rewriting, which fits tasks whose experience is narratable. However, in scientific discovery and optimization, experience is often a quantity measured by an oracle under a specific context. Rewriting it as text leaves no index for where a record should be, replaces a measurement with a description, and cannot express how interventions interact. To address this, we argue that agent memory for biomolecule optimization should instead be indexable, quantitative, and structured, and we introduce MEMIG. This memory construction framework realizes these three properties. In detail, MEMIG addresses each insight with a domain-grounded identifier and accumulates the quantitative effect measured by a property oracle, so that updates remain local and retrieval becomes an exact lookup. Next, MEMIG connects insights whose interventions are applied together and measures their epistasis by decomposing each evaluated set. Our results show that MEMIG improves performance in most settings across in silico antibody optimization tasks.
