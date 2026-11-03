---
title: "FB-MOAC: A Reinforcement Learning Algorithm for Forward-Backward Markov Decision Processes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00130"
tags: ["前后向MDP", "多目标强化学习", "Actor-Critic"]
---

# FB-MOAC: A Reinforcement Learning Algorithm for Forward-Backward Markov Decision Processes

提出前后向马尔可夫决策过程框架与FB-MOAC算法，在数理金融与移动资源管理任务上优于现有方法。

[阅读原文](https://arxiv.org/abs/2611.00130)

## 内容

arXiv:2611.00130v1 Announce Type: cross
Abstract: Reinforcement learning (RL) algorithms are effective in solving problems that can be modeled as Markov decision processes (MDPs).
These algorithms primarily target forward MDPs whose dynamics evolve over time from an initial state.
However, several important problems in different scenarios including stochastic control and network systems exhibit both a forward and a backward dynamics. As a consequence, they cannot be expressed as a standard MDP, thereby calling
for a novel theory for RL in this context.
Accordingly, this work introduces the concept of Forward-Backward Markov Decision Processes (FB-MDPs)
for multi-objective problems,
develops a novel theoretical framework to characterize their optimal solutions,
and proposes a general forward-backward step-wise template
that allows to adapt RL algorithms for FB-MDP problems.
A Forward Backward Multi Objective Actor Critic (FB-MOAC) algorithm is introduced accordingly
to obtain optimal policies with guaranteed convergence and a competitive rate with respect to standard approaches in RL.
FB-MOAC is evaluated on diverse use cases in the context of mathematical finance and mobile resource management.
The obtained results show that FB-MOAC outperforms the state of the art across different metrics,
highlighting its ability to learn and maximize rewards.
