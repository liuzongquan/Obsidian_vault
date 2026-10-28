---
title: "Batching the Reflective Optimization Loop: Parallel Proposals Make GEPA Faster and Better"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36774"
tags: ["GEPA", "批量优化", "反思优化"]
---

# Batching the Reflective Optimization Loop: Parallel Proposals Make GEPA Faster and Better

将GEPA反思式文本优化改为批量候选并行评估，多数运行耗时减半，LiveBench-Math分数由68.9%升至72.1%。

[阅读原文](https://arxiv.org/abs/2610.36774)

## 内容

arXiv:2610.36774v1 Announce Type: new
Abstract: Reflective text optimization makes agentic systems better, but the optimization loop is itself a resource-hungry workload whose sequential structure leaves parallel evaluation capacity idle. We extend the open-source GEPA optimizer to propose and evaluate a batch of candidates on each optimization step instead of one candidate at a time. In our sweep on two tasks, most batched runs finished in half the wall-clock time or less, and the fastest in about a quarter to a third. Batched settings also achieved higher held-out test scores, from 68.9% to 72.1% on LiveBench-Math (with $2\times2$) and from 49.0% to 60.0% on HoVer (with $8\times1$). A simple runtime model explains the measured speedups under a finite worker pool, and batched settings also spend their metric-call and dollar budgets more efficiently. We frame the axes along which a reflective optimization step can scale in parallel, a first look at allocating a fixed optimization budget across them.
