---
title: "Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00752"
tags: ["变更成本", "AI编程Agent", "可解性边界"]
---

# Complexity as Change Cost: A Unified Software Complexity Model and the Solvability Boundary of AI Coding Agents

以变更期望成本定义软件复杂度，并从SWE-bench反推Agent单步可靠度由0.83升至0.965。

[阅读原文](https://arxiv.org/abs/2612.00752)

## 内容

arXiv:2612.00752v1 Announce Type: new
Abstract: Software complexity research speaks four incommensurable languages: complexity of code, of problem and state space (Brooks, Moseley and Marks), of working memory (Sweller, Ousterhout), or of the dependency graph. Practice picked the most computable, which fails where gates need it; AI coding agents make it a daily decision: what to hand to an agent.
We define complexity as the expected cost of a typical change, relative to a change distribution, a partitioning, and an executor profile: an additive scalar - locate, model, write, verify, ripple. The Brooks essential/accidental dichotomy becomes operational - essential complexity is the infimum of change cost over all feasible partitions. Layering, the modular monolith, microservices, and DDD become special cases of one constrained graph-partitioning problem; aggregate boundaries turn verification from a product into a sum; changes are graded by the design surface they touch (code, schema, data pipeline), each paying in a different component.
Agent solvability reduces to three hard constraints; back-inference from public benchmarks calibrates per-step reliability $p$ from 0.83 (2025) to 0.965 (2026), making the measured SWE-bench staircase the arithmetic of $R = p^n$.
Whether a feature lands scattered across modules is predicted by change count and author concentration (cross-validated AUC 0.62; leave-one-repo-out 0.63); frozen coefficients transfer cold to unseen microservice and data-warehouse systems (0.586, 0.67), and an ex-ante guardrail replicated alarm precision on three systems (lift 1.88/1.87). The dispersion-to-defect link was null under three instruments; guardrails are therefore qualified as change-organization risk predictors. Directions and orderings extrapolate; magnitudes do not. Eight falsifiable predictions and an executable governance protocol close the paper.
