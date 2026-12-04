---
title: "UnitFL: Low-Latency Heterogeneous Federated Learning across the Edge-Cloud Continuum"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05426"
tags: ["UnitFL", "联邦学习", "边云协同"]
---

# UnitFL: Low-Latency Heterogeneous Federated Learning across the Edge-Cloud Continuum

提出UnitFL网络划分与滚动窗口单元分配启发式，在异构联邦学习下消除逐轮计算开销并缩短实际执行时间。

[阅读原文](https://arxiv.org/abs/2612.05426)

## 内容

arXiv:2612.05426v1 Announce Type: cross
Abstract: Federated Learning across the computing continuum faces severe challenges from device heterogeneity, data non-IIDness, and uneven global parameter training, which often lead to client drift, high orchestration overhead, and biased global updates. While existing strategies like layer freezing and dynamic dropout adapt to constrained devices, they frequently rely on computationally heavy greedy heuristics or suffer from uneven parameter training. To bridge this gap, this paper introduces UnitFL, a novel algorithm for neural network partitioning and resource-aware, in-advance task distribution. UnitFL replaces heavy greedy matching with a rolling-window unit distribution heuristic to guarantee structural training evenness while significantly reducing runtime overhead. Comprehensive evaluations across DenseNet-40 and ResNet-18 architectures under Gaussian and Uniform device capacity profiles demonstrate that UnitFL eliminates per-round computation overhead and achieves faster wall-clock execution times compared to state-of-the-art frameworks. Although trade-offs exist regarding low-power device utilization, UnitFL successfully establishes that structural training evenness and lower runtime overhead are highly achievable in heterogeneous FL environments.
