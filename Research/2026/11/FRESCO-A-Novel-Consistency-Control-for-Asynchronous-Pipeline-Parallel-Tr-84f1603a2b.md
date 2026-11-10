---
title: "FRESCO: A Novel Consistency Control for Asynchronous Pipeline Parallel Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11238"
tags: ["FRESCO", "异步流水并行", "LLM预训练"]
---

# FRESCO: A Novel Consistency Control for Asynchronous Pipeline Parallel Training

FRESCO将异步流水更新建模为约束优化以消除梯度不一致，深度32流水线下迭代数减少43%、耗时减少30%。

[阅读原文](https://arxiv.org/abs/2611.11238)

## 内容

arXiv:2611.11238v1 Announce Type: cross
Abstract: Asynchronous pipeline parallelism can accelerate distributed model training, but suffers from instability caused by inconsistent gradient computations. We identify a fundamental source of this inconsistency: error signals are coupled to forward-time features, not just parameter states. This means that parameters may evolve as long as they preserve forward-equivalence. Leveraging this insight, we introduce FRESCO, which frames asynchronous updates as a constrained optimization problem: it finds the minimal update modification that acts trivially on the activation subspace. We demonstrate that FRESCO consistently outperforms representative asynchronous baselines in LLM pre-training, with the gains most pronounced under deep pipelines and high inconsistency levels: at pipeline depth 32, it reaches the same loss as the strongest baseline with 43% fewer iterations and 30% less wall-clock time, while requiring 8~921$\times$ less memory overhead. Moving beyond the current limitations, FRESCO establishes a new foundation for high-utilization pipeline parallel training, providing a scalable path for large-model development on diverse, resource-constrained systems.
