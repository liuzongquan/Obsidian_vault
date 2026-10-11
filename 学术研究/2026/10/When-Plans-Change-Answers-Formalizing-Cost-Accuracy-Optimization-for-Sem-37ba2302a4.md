---
title: "When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 72
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.08089"
tags: ["语义查询", "代价-精度", "查询计划"]
---

# When Plans Change Answers: Formalizing Cost-Accuracy Optimization for Semantic Queries

给出语义查询引擎代价-精度优化的形式化定义，证明点态确定性策略下精度与计划无关并分析其计算复杂度。

[阅读原文](https://arxiv.org/abs/2610.08089)

## 内容

arXiv:2610.08089v2 Announce Type: replace-cross
Abstract: In semantic query engines, predicates are evaluated by machine-learned models, and the choice of a query plan affects not only the cost of a query but also its result. Existing systems either apply a fixed threshold to each semantic operator or tune accuracy per operator, without accounting for how errors propagate through joins. We give a formal problem definition for cost-accuracy optimization of such queries. Our starting point is the calibrated confidence that decision models such as Jev attach to each decision. It yields an expected error for every decision; weighting these errors by each decision's contribution to the output (in the simplest case, its fan-out) gives the expected output quality of a plan without any labeled data, and the same computation in reverse turns an output-level accuracy target into a price on each base or intermediate tuple. Building on this, we define an oracle semantics for relational algebra with semantic operators, physical plans as pairs of a logical plan and a decision policy, declarative output-level targets, and a hierarchy of plan equivalence. We show that accuracy is plan-invariant under pointwise-deterministic policies, and that selection pushdown is not quality-sound when escalation bands are calibrated on the plan's own candidates. Expected quality can be computed in polynomial time under bag semantics; under set semantics it follows the dichotomy of tuple-independent probabilistic databases when every relation carries a semantic predicate. Choosing which tuples to drop is NP-hard, while the optimization problem decomposes into per-tuple decisions through two Lagrange multipliers, and, with what we call confidence-centric skipping, tuples that can no longer affect the target are skipped without being scored. Simulations on a synthetic workload illustrate these effects; an evaluation on real engines is left for future work.
