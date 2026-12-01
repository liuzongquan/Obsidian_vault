---
title: "Planning Ahead Under Rate Limits: Rolling-Horizon CP-SAT Scheduling for Heterogeneous LLM Agent Fleets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40366"
tags: ["CP-SAT", "Agent调度", "速率限制"]
---

# Planning Ahead Under Rate Limits: Rolling-Horizon CP-SAT Scheduling for Heterogeneous LLM Agent Fleets

用CP-SAT与滚动时域调度多供应商LLM Agent工作流，完工时间比HEFT基线减少45%。

[阅读原文](https://arxiv.org/abs/2611.40366)

## 内容

arXiv:2611.40366v1 Announce Type: new
Abstract: Multi-step LLM workflows increasingly mix models from several providers. Each model has its own skills, price, speed, context window and reliability, and providers cap the tokens and requests a client may send per minute. Deciding which model runs each task and when is therefore a scheduling problem, yet most orchestrators decide one call at a time. We formulate it as a constraint program solved with OR-Tools CP-SAT. Each feasible (task, model) pair is an optional interval, and a second, 60-second interval per pair turns these per-minute limits into two cumulative constraints without time buckets. Precedence, concurrency and the budget are constraints (the budget is relaxed only when it cannot be met), and the objective trades makespan, cost and risk. Because LLM calls drift from their estimates, fail and spawn follow-up work, a rolling-horizon engine re-solves the remaining work when execution departs from the plan. On 20 held-out random workflows with 3 stochastic realizations each, in a seeded simulator with common random numbers, the scheduler finishes 98.8 s sooner than a capacity-aware online HEFT baseline (95% CI [59.9, 140.6]; a 45% reduction) and costs 11% less, with a median solve time of 20 ms (mean total 1.10 s per run). Re-planning, however, is not free: solving once and never re-planning is faster still, by 24.6 s (CI [8.8, 42.6]), with no detectable difference in cost. A post-hoc analysis places most of that gap in runs whose re-solves had to relax the budget, which shifts work onto a free but single-slot local model. On 80 fresh workflows, a pre-registered change that prices the overspend instead of minimizing it first recovers about 72% of the single solve's lead on those workflows at a small extra spend, which supports this account, and the advantage over HEFT holds. A reliability-first router completes more tasks at about 9x the cost. Code and data are released.
