---
title: "Which Model for Which Role? Cost-Efficient Pareto Recommendation for LLM Agentic Workflows"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26676"
tags: ["CC-Gittins", "Pareto推荐", "Agent工作流"]
---

# Which Model for Which Role? Cost-Efficient Pareto Recommendation for LLM Agentic Workflows

提出成本耦合的Gittins多目标搜索，在8个质量-成本矩阵上以约10%的穷举成本找回大部分Pareto前沿。

[阅读原文](https://arxiv.org/abs/2610.26676)

## 内容

arXiv:2610.26676v2 Announce Type: replace-cross
Abstract: LLM agentic workflows increasingly employ different models for specialized roles. Users may prefer different trade-offs between task quality and deployment cost, sometimes also considering latency. Finding good assignments incurs a separate search cost from evaluating multiple candidates. We introduce Cost-Coupled Gittins (CC-Gittins), a multi-objective extension of single-objective cost-aware Gittins search for Pareto recommendation. It exploits the coupling between evaluation and deployment costs: assignments that cost more to deploy also cost more to evaluate. The search alternates between seeking higher quality and lower deployment cost, reusing each evaluation to inform both searches. After each batch, CC-Gittins recommends assignments that are nondominated under uncertainty-adjusted estimates of quality and deployment cost. We evaluate CC-Gittins on eight quality--cost matrices from workflows with two to five roles and up to 1,681 candidate assignments. We also evaluate the method with latency as a third objective. Across the eight benchmarks, CC-Gittins recovers a substantial fraction of the true Pareto frontier at roughly 10% of the exhaustive-evaluation cost, and recovers most of the frontier with few false positives by 30%.
