---
title: "Joint Consistency: A Unified Test-Time Aggregation Framework via Energy Minimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06219"
tags: ["Joint Consistency", "测试时聚合", "Ising能量"]
---

# Joint Consistency: A Unified Test-Time Aggregation Framework via Energy Minimization

提出Joint Consistency，把测试时多轨迹聚合建成Ising型能量最小化并给出近似求解，数学与代码推理基准优于基线。

[阅读原文](https://arxiv.org/abs/2605.06219)

## 内容

arXiv:2605.06219v2 Announce Type: replace
Abstract: This paper studies test-time aggregation, an approach that generates multiple reasoning traces and aggregates them into a final answer. Most existing methods rely on evaluation signals collected from candidate traces in isolation or answer frequencies, while ignoring comparative interactions among candidates. We propose Joint Consistency (JC), formulated as a constrained Ising-type energy minimization problem, which employs both independent evaluation signals and pairwise comparisons using LLM-as-a-judge. JC provides a unified framework for test-time aggregation that subsumes typical voting and weighted aggregation methods as special cases. Moreover, we develop an efficient approximation strategy that makes interaction modeling practical for large-scale test-time aggregation. Experiments on math and code reasoning benchmarks show that JC outperforms existing baselines across tasks, judge models, trace budgets, and trace-generation settings, with particularly pronounced gains on challenging problems.
