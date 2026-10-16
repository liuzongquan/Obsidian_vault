---
title: "Runtime Monitoring of Supermartingale Certificates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19701"
tags: ["Supermartingale", "运行时监控", "证书"]
---

# Runtime Monitoring of Supermartingale Certificates

提出超鞅证书的运行时监控问题与基于投注序贯检验的监测算法，可控制误报概率。

[阅读原文](https://arxiv.org/abs/2610.19701)

## 内容

arXiv:2610.19701v1 Announce Type: new
Abstract: Supermartingale certificates formally guarantee temporal properties of discrete and continuous-time stochastic dynamical systems. However, these guarantees rely on a mathematical model of the world, leaving a sim-to-real gap that can invalidate them for the deployed system. We formulate the runtime monitoring problem for supermartingale certificates, in which a monitor observes a single system trajectory and raises an alarm when there is sufficient statistical evidence that the supermartingale certificate has been violated during execution. We present an algorithm to automatically construct a monitor using betting-based sequential tests that bound the probability of ever raising a false alarm at a user-specified level. Within this betting framework, we formulate strategies that allow the monitor to exploit spatial regularity to improve detection power while preserving this statistical guarantee. We demonstrate the efficacy of our approach on supermartingale certificate benchmarks from the literature.
