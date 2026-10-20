---
title: "Do We Need Asynchronous SGD? On the Near-Optimality of Synchronous Methods"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.03802"
tags: ["同步SGD", "分布式优化", "时间复杂度"]
---

# Do We Need Asynchronous SGD? On the Near-Optimality of Synchronous Methods

理论分析同步SGD与m-Synchronous SGD，在异构计算通信场景下证明其接近最优。

[阅读原文](https://arxiv.org/abs/2602.03802)

## 内容

arXiv:2602.03802v2 Announce Type: replace-cross
Abstract: Modern distributed optimization methods mostly rely on traditional synchronous approaches, despite substantial recent progress in asynchronous optimization. We revisit Synchronous SGD and its robust variant, called $m$-Synchronous SGD, which can be interpreted as a method with a backup-worker strategy, and theoretically show that they are nearly optimal in many heterogeneous computation and communication scenarios, which is somewhat unexpected. We analyze the synchronous methods under random times and adversarial partial participation of workers, and prove that their time complexities are optimal in many practical regimes, up to logarithmic factors. While synchronous methods are not universal solutions and there exist tasks where asynchronous methods may be necessary, we show theoretically that they are sufficient for many modern heterogeneous computation and communication scenarios.
