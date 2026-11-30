---
title: "R2D-RL: A RoboCup 2D Soccer Environment for Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18786"
tags: ["R2D-RL", "RoboCup 2D", "MARL环境"]
---

# R2D-RL: A RoboCup 2D Soccer Environment for Multi-Agent Reinforcement Learning

发布连接RoboCup 2D仿真与Python多智能体强化学习接口的环境R2D-RL，支持混合动作空间、动作掩码与EPV奖励塑形及11v11全场基准。

[阅读原文](https://arxiv.org/abs/2606.18786)

## 内容

arXiv:2606.18786v3 Announce Type: replace
Abstract: Robot soccer is a challenging testbed for multi-agent reinforcement learning because it combines partial observability, cooperative and adversarial interaction, sparse rewards, and long-horizon tactical behavior. RoboCup 2D Soccer Simulation (RCSS2D) provides a mature robot-soccer platform, but its competition-oriented server-client architecture is difficult to use directly with modern Python-based MARL workflows. We introduce R2D-RL, a reinforcement learning environment that connects RCSS2D and HELIOS-based player clients to a Python MARL interface through shared-memory communication and cycle-level synchronization. R2D-RL supports full-field and scenario-based training with configurable opponents, Base discrete and Hybrid parameterized action spaces, action masks, expected possession value (EPV)-based reward shaping, and parallel execution. We provide front-goal scenarios and an 11-vs-11 full-field benchmark, together with baseline results.
