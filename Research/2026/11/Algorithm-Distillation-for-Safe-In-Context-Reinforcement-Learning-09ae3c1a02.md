---
title: "Algorithm Distillation for Safe In-Context Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21524"
tags: ["Safe AD", "上下文强化学习", "A-Lag"]
---

# Algorithm Distillation for Safe In-Context Reinforcement Learning

改进去安全上下文强化学习的算法蒸馏，加入预算感知教师与测试时A-Lag调整，五个环境中平均单回合成本均下降。

[阅读原文](https://arxiv.org/abs/2611.21524)

## 内容

arXiv:2611.21524v1 Announce Type: cross
Abstract: Safe in-context reinforcement learning (Safe ICRL) asks a policy with fixed parameters to improve on an unseen constrained task from its interaction history while aiming to keep its cost within a budget. Prior work studied Safe ICRL on five benchmarks in three families: a grid world with a hidden goal and obstacles (DarkRoom), continuous navigation where goals and hazards stay invisible until reached (PointGoal, CarGoal), and locomotion with a hidden velocity limit (HalfCheetah, Ant). Safe Algorithm Distillation (Safe AD), trained on the learning histories of a safe RL algorithm, has shown adaptation failures in prior evaluations. For example, in the locomotion tasks its return stays below zero, and it rarely reaches the goal in CarGoal. We revisit two parts of Safe AD. First, we distill a budget-aware teacher with two phases. It searches for the hidden task, exploring more when more budget remains. After its first reward or cost, an expert policy exploits the task within the remaining budget. We collect the teacher's histories under fixed or dynamic budgets. Dynamic budgets increase the occupancy entropy of the return and budget inputs in every environment, and at test time they improve return and lower cost in DarkRoom and HalfCheetah. Second, we propose A-Lag, a test-time adjustment that reweights the distilled policy's actions by their predicted cost, with an adaptive Lagrange multiplier that is updated from the costs observed. In our experiments, A-Lag had lower mean episode cost than Safe AD in all five environments, with lower mean final return in four.
