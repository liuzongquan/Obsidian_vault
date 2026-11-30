---
title: "Bayesian Language Decision: Looking Back and Planning Ahead"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35411"
tags: ["BLaDe", "贝叶斯决策", "System1与System2"]
---

# Bayesian Language Decision: Looking Back and Planning Ahead

提出免训练的贝叶斯语言决策框架BLaDe，用单一权重融合观测、近期历史与规划目标三种上下文查询冻结actor，平均成功率由14.76%升至40.38%。

[阅读原文](https://arxiv.org/abs/2611.35411)

## 内容

arXiv:2611.35411v1 Announce Type: new
Abstract: System I decision models select among candidate actions directly, whereas System II models allocate additional inference-time computation to deliberative planning. Pairing the two lets a fast actor pursue long-horizon plans without invoking the planner at every step. Between planner calls, however, each decision must weigh what recent interactions reveal against where the plan points. We treat this trade-off as Bayesian inference over actions, with the past forming a prior and the planned future serving as evidence. Scoring this evidence directly would require knowing where each action leads. Under a simple factorization, Bayes' rule instead recasts it as how much the planned future raises or lowers each action's probability under the actor itself. We introduce Bayesian Language Decision (BLaDe), a training-free framework that queries one frozen actor under three contexts (the observation alone, with recent history, and with the planner's target) and combines the answers through a single weight $w$ that sets how far the plan may override the past. Across three System I models and four interactive benchmarks, BLaDe improves success over the actor alone in every actor-environment pair, raising average success from 14.76% to 40.38% at w=2 and cutting environment actions on ALFWorld household tasks by up to 52.5%, all without updating the actor.
