---
title: "POISE: Curvature-Aware Critic Regularization for Smooth Actor-Critic Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31835"
tags: ["POISE", "actor-critic", "曲率正则"]
---

# POISE: Curvature-Aware Critic Regularization for Smooth Actor-Critic Control

提出以曲率加权能量正则化critic的POISE，TD3六项连续控制任务平滑度平均改善5.9倍。

[阅读原文](https://arxiv.org/abs/2611.31835)

## 内容

arXiv:2611.31835v1 Announce Type: cross
Abstract: Actor-critic methods achieve high returns in robotic control, yet trained actors exhibit high-frequency action oscillations. Most smoothness methods constrain the actor, whereas PAVE regularizes the critic by separately penalizing action-gradient variation and encouraging negative action curvature. The same gradient change, however, moves the critic's preferred action farther where the critic is flat, and separate penalties do not measure this motion. We characterize this motion through the greedy shift, which approximates greedy-action displacement across state transitions to first order under local concavity. Since displacement alone does not reflect its critic-value consequences, the analysis further shows that the shift's curvature-weighted energy approximates the value lost by retaining the previous greedy action to second order. Based on this relationship, POISE regularizes the curvature-weighted energy along temporal and spatial state displacements. It employs a saddle-free curvature metric and reward-scale-consistent scaling while leaving the actor unchanged. On six continuous control tasks with TD3, POISE reduces the smoothness score on every task by $5.9\times$ on average ($4.5\times$ geometric mean), compared with $2.2\times$ ($1.9\times$) for the strongest baseline, and achieves the lowest score on five tasks. Paired return intervals include zero on four tasks, with a 14% increase on Ant and an 11% decrease on Hopper.
