---
title: "After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35069"
tags: ["CuDPlan", "GPU规划器", "势函数启发式"]
---

# After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner

论文复活GPU规划器CuDPlan并加入有限域势函数启发式，在1827个基准任务上5分钟解出668个。

[阅读原文](https://arxiv.org/abs/2611.35069)

## 内容

arXiv:2611.35069v1 Announce Type: new
Abstract: CuDPlan was an early GPU planner for cost-optimal classical planning. It combined a compact postfix representation of grounded actions with batched state expansion on the graphics card and hash-based duplicate detection on the CPU. After a long period in which the code no longer compiled on current hardware, we revived it and extended it with a new family of finite-domain potential heuristics. The extension is deliberately non-invasive: the original atomic sidecar format and its default behavior are preserved, while a versioned sidecar carries conjunctions of state-bit literals and two integer weights per feature. Offline, a mixed-integer linear program selects unary and pairwise features and their weights; online, the GPU evaluates the resulting potential in the existing A\* loop. On the 1,827 tasks of a recent GPU-planning benchmark suite, the revived planner with unary potentials solves 668 tasks in five minutes, more than the published results of a GPU-accelerated h2 planner in thirty (obtained on different hardware); a portfolio that runs it for five minutes and then hands over to Fast Downward with LM-cut solves 1,003 tasks within thirty minutes, against 968 for LM-cut alone.
