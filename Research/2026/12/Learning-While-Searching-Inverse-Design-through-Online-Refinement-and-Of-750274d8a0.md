---
title: "Learning While Searching: Inverse Design through Online Refinement and Offline Reuse"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40053"
tags: ["ORO", "逆向设计", "代理模型"]
---

# Learning While Searching: Inverse Design through Online Refinement and Offline Reuse

提出在线精炼离线复用框架ORO，在多个逆向设计基准上以更少仿真取得最低中位误差。

[阅读原文](https://arxiv.org/abs/2611.40053)

## 内容

arXiv:2611.40053v1 Announce Type: new
Abstract: Inverse design seeks physical parameters that produce a specified response; it is hard when the mapping is nonlinear or non-unique and each simulation is expensive. We introduce ORO (Online Refinement, Offline Reuse), which learns while it searches by coupling a forward surrogate with a target-conditioned inverse design network. Online, the inverse network proposes a design for the target; the simulated response corrects the surrogate, and gradients through it move the inverse network toward the target, with neither simulator derivatives nor an acquisition function. Offline, every accumulated design-response pair retrains the surrogate at no extra simulation cost, and the inverse network is retrained through it; a decreasing fraction of calls explore from the best design found so far. With every call counted and all methods searching the same bounds, ORO attains the lowest median error at 2,800 calls per target against a genetic algorithm, CMA-ES, Bayesian optimization, TuRBO and AutoTandemML. On an ill-conditioned Rosenbrock benchmark its median error of 1.3e-6 is 10 times below CMA-ES (25/30 paired wins) and 129 times below TuRBO (30/30); on a resonance benchmark it is 45 times below TuRBO (26/30); on a pole-zero benchmark it is level with TuRBO and beats all other methods. TuRBO leads at small budgets when each target starts from scratch. Offline retraining is what makes the surrogate's gradients useful, reducing the true error on 92% and 79% of steps against 47% without it. Designing 30 targets in sequence from a task-agnostic warm-up, ORO keeps the lowest median error on all three benchmarks, 282 times below TuRBO on Rosenbrock and 20 times below on resonance. On a band-pass filter designed with a commercial full-wave solver, ORO reaches a compliant design in about 1,200 simulations, against 16,300 for a surrogate-based genetic approach.
