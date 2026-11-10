---
title: "BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09218"
tags: ["BOXBOX", "Harness自改进", "PerfRace"]
---

# BOXBOX: Recursive Harness Self-Improvement for Long-Running Performance Optimization

论文提出可在任务中递归修订Harness的BOXBOX并发布PerfRace基准，4小时加速达1.70倍优于最强基线1.54倍。

[阅读原文](https://arxiv.org/abs/2611.09218)

## 内容

arXiv:2611.09218v2 Announce Type: replace-cross
Abstract: Automated harness optimization improves agents by learning from trajectories and task feedback. Existing offline methods use reference answers to optimize harnesses for reuse on held-out tasks. However, many real-world tasks are open-ended, while long runs expose new difficulties that offline-optimized harnesses may not address. To study harness optimization in these settings, we introduce PerfRace, a benchmark for long-running performance optimization of software projects, and investigate whether agents can use task-specific experience to recursively improve their harnesses during an ongoing task. To this end, we introduce BOXBOX, which enables agent-triggered harness revision and kernel-managed hot reloading while preserving execution context. We evaluate BOXBOX on PerfRace under matched test-time budgets, comparing it with Frozen Harness, offline Harness Evolution, and Harness Scaling. BOXBOX achieves higher speedup with more efficient use of task time and model cost, reaching a Speedup@4h of 1.70x, compared with 1.54x for the strongest baseline.
