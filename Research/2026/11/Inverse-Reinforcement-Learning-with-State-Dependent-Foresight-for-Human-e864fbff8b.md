---
title: "Inverse Reinforcement Learning with State-Dependent Foresight for Human Decision-Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34351"
tags: ["逆强化学习", "SC-AIRL", "人类决策"]
---

# Inverse Reinforcement Learning with State-Dependent Foresight for Human Decision-Making

提出SC-AIRL把有界且依赖状态的前瞻纳入规划，行人过街任务top-1准确率从0.549升至0.647。

[阅读原文](https://arxiv.org/abs/2611.34351)

## 内容

arXiv:2611.34351v1 Announce Type: cross
Abstract: Computational modeling of behavior represents individuals with a model fitted to their observed behavior and characterizes them through its parameters. Naturalistic tasks incorporate the complexity of real environments and yield high-dimensional behavioral trajectories. Inverse reinforcement learning (IRL) infers the latent reward function underlying these trajectories. Standard IRL, however, assumes effectively infinite-horizon planning, whereas human foresight is both bounded and state-dependent. Here we introduce SC-AIRL (State-Conditional Adversarial IRL), which builds these two cognitive properties into the planner. Per-depth policies share one reward but differ in how far ahead they sum it explicitly. A state-conditional router mixes them according to the current state. Across held-out episodes in pedestrian crossing and highway overtaking tasks, SC-AIRL improves imitation over Standard AIRL, raising top-1 accuracy from 0.549 to 0.647 and from 0.629 to 0.718, respectively, while more closely reproducing participant behavior in rollouts. Inferred planning depth correlates with self-reported anxiety and motor impulsivity. SC-AIRL thus reproduces human behavior more closely than Standard AIRL while providing an interpretable, model-derived measure of state-dependent foresight.
