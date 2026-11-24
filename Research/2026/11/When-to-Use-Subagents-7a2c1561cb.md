---
title: "When to Use Subagents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.19759"
tags: ["SAIGE", "子智能体", "任务分解"]
---

# When to Use Subagents

将轨迹建模为依赖图，发现子智能体适合稀疏桥边结构，并提出仅在预测桥边处派生子智能体的SAIGE机制。

[阅读原文](https://arxiv.org/abs/2609.19759)

## 内容

arXiv:2609.19759v3 Announce Type: replace
Abstract: When should a task be delegated to subagents? We answer this at the granularity of individual trajectories. Modeling a trajectory as a dependency graph, we identify bridge edges, whose removal separates the trajectory into independent components, and show that the agent orchestration pattern should match this bridge-edge structure. Our experiments on long-horizon benchmarks indicate that subagents tend to benefit sparse bridge-edge structures, whereas tightly coupled trajectories are often better handled by a single agent. We instantiate this principle as SAIGE, a lightweight mechanism that spawns subagents only at predicted bridge edges and resolves their connections lazily, achieving a favorable trade-off between context efficiency and task performance where the structure admits decomposition. We further observe that scaling the agent pool or recursion depth does not reliably help, in line with the view that orchestration should follow the bridge-edge pattern.
