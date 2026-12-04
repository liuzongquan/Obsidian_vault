---
title: "Learning a Unified Policy for Flexible Job-Shop Scheduling With Composable Timing Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05285"
tags: ["PACT", "作业车间调度", "时序约束"]
---

# Learning a Unified Policy for Flexible Job-Shop Scheduling With Composable Timing Rules

PACT用统一策略覆盖16种时序约束组合，其中14个与专用策略差距在1%以内。

[阅读原文](https://arxiv.org/abs/2612.05285)

## 内容

arXiv:2612.05285v1 Announce Type: new
Abstract: Deep reinforcement learning (DRL) policies for flexible job-shop scheduling are typically trained under fixed timing constraints, limiting their reuse when industrial requirements change. This paper proposes Policy Across Composable Timing Rules (PACT), a unified framework accommodating four timing constraints: minimum time lags, attached sequence-dependent setup times, machine unavailability windows, and job release dates. By exploiting their shared property of delaying operation starts, PACT uses a constraint descriptor to configure a common state transition, action mask, and makespan estimator across all 16 combinations. The estimator is proven to lower-bound the makespan of every feasible completion of a partial schedule and to be exact at termination, supporting an aligned undiscounted stepwise reward with action-independent initialization. In a simulated modular construction factory, a single policy trained on 12 combinations achieves makespan equivalence to combination-specific specialists within a 1% margin on 14 of the 16 combinations, including all four unseen during training. For 80-module production batches, its makespans are on average 3.18% and 4.01% lower than those of the specialists and the best of four dispatching rules, respectively. A separately trained PACT policy achieves equivalence or non-inferiority to its specialists in pooled analyses of six public test sets. These findings demonstrate the potential of a single reusable policy to accommodate changing industrial timing constraints within the studied rule types and parameter ranges.
