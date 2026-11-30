---
title: "A Design Space for Data Agents: Insights from KDD Cup 2026"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28970"
tags: ["KDD Cup 2026", "数据Agent", "设计空间"]
---

# A Design Space for Data Agents: Insights from KDD Cup 2026

分析KDD Cup 2026数据Agent竞赛前十名方案，归纳出工作流编排、分析函数与工作状态三层设计空间及证据共享带来的同源错误风险。

[阅读原文](https://arxiv.org/abs/2611.28970)

## 内容

arXiv:2611.28970v2 Announce Type: replace-cross
Abstract: Data agents interpret analytical requests, gather evidence from heterogeneous sources, and compute results within finite resource budgets. We analyze the final code submissions of the ten highest-ranked teams in the KDD Cup 2026 Data Agents for Complex Data Analysis competition. We organize the observed design choices into three interacting layers, covering workflow orchestration, analytical functions, and working state. The comparison reveals recurring patterns for allocating computation in response to task progress, structuring evidence for computation and assessment, and preserving reusable artifacts with their provenance. Candidates that rely on the same evidence can inherit the same error, so interpreting their agreement requires tracing those dependencies. The design space motivates controlled evaluations of how resource allocation, evidence sharing, and targeted recovery affect task completion and correctness.
