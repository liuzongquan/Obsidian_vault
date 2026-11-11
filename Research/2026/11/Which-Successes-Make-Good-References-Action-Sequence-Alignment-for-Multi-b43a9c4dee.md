---
title: "Which Successes Make Good References? Action-Sequence Alignment for Multi-Turn On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13135"
tags: ["策略内蒸馏", "动作序列对齐", "LCS"]
---

# Which Successes Make Good References? Action-Sequence Alignment for Multi-Turn On-Policy Distillation

将多轮工具Agent的示范选择建模为最优传输，用最长公共子序列选参考轨迹，ALFWorld与τ³-bench均提升。

[阅读原文](https://arxiv.org/abs/2611.13135)

## 内容

arXiv:2611.13135v1 Announce Type: cross
Abstract: On-policy distillation (OPD) reduces train-inference distribution mismatch by supervising a student on its own trajectories. For multi-turn tool-use agents, conditioning the teacher on a validated same-task successful trajectory as a reference can provide useful hindsight, but different successes may reach incompatible interaction states and offer misleading supervision. We cast successful-reference selection as a free-target optimal transport problem, which reduces to assigning each failed trajectory its most compatible successful reference. Because latent state paths are hidden, we use action-sequence alignment as an observable proxy for compatibility and instantiate it with longest common subsequence (LCS), which identifies a shared ordered backbone of actions while allowing recoverable detours. This perspective makes trajectory compatibility the central criterion for reference selection in multi-turn OPD. Experiments on ALFWorld and the airline domain of $\tau^3$-bench show that LCS is the only evaluated reference selector to improve over reference-free OPD on both ALFWorld overall scores and all three airline metrics. Without further optimization, the airline-trained models also transfer to the retail domain, where LCS improves all three metrics.
