---
title: "Multiplicative vs. Additive State Coupling in Learned Optimizer Schedules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32801"
tags: ["学习优化器", "MAX-CUT", "分布外泛化"]
---

# Multiplicative vs. Additive State Coupling in Learned Optimizer Schedules

比较学习式优化器调度中的乘性与加性状态耦合，发现双线性耦合的分布外迁移显著优于加性消融。

[阅读原文](https://arxiv.org/abs/2610.32801)

## 内容

arXiv:2610.32801v1 Announce Type: cross
Abstract: We learn schedules for a continuous penalty relaxation of MAX-CUT by backpropagating through an unrolled classical solver. A state-blind schedule generalizes to instances substantially larger than those used for training. A state-adaptive bilinear schedule also generalizes out of distribution, outperforming its untrained baseline across 15 seeds ($t=4.1$). By contrast, an additive ablation with identical inputs and output heads is statistically indistinguishable from the bilinear model in distribution but performs worse than its own baseline out of distribution ($t=-11.7$). This separation appears without regularization and persists across a $30$ round weight-decay sweep: the bilinear advantage remains significant at every tested value, whereas the additive model never recovers. The results in this setting isolate how solver state enters the schedule, rather than state adaptivity alone, as the architectural distinction associated with out-of-distribution transfer.
