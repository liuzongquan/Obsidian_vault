---
title: "PoolBot: A Humanoid Robot for Playing Complete Racks of Pool"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01696"
tags: ["PoolBot", "人形机器人", "台球"]
---

# PoolBot: A Humanoid Robot for Playing Complete Racks of Pool

提出分层框架让人形机器人在仿真中打完整台球局，击球方向中位误差0.10度，512个随机布局清台率79.1%。

[阅读原文](https://arxiv.org/abs/2612.01696)

## 内容

arXiv:2612.01696v1 Announce Type: cross
Abstract: Humanoid robots have made rapid progress in locomotion and whole-body control, but still struggle with tasks that combine moving around a scene with precise tool use. Pool is one such task: a small error in the cue ball's launch direction makes the object ball miss the pocket, and before each shot the robot must walk to a spot from which it can strike without the cue touching the table or other balls. To address these challenges, we present PoolBot, a hierarchical framework that integrates an execution-aware shot planner with reinforcement learning (RL) policies for walking and striking. The planner determines the next shot, specified by the launch direction and speed of the cue ball, together with the base pose from which the robot plays it. It keeps only shots that pass a kinematic feasibility check and ranks them by Monte Carlo simulation under launch errors larger than those of the striking policy. A goal-conditioned walking policy moves the robot to the planned base pose, and a striking policy, trained as an RL residual on a scripted stroke, executes the commanded launch with a forearm-mounted cue. On a simulated Unitree G1, the striking policy achieves median launch errors of 0.10 degrees in direction and 5 mm/s in speed, and the full system clears all eight object balls in 79.1% of 512 held-out random layouts. To our knowledge, this is the first system in which a humanoid robot plays complete games of pool, walking between shots. Code: https://github.com/Alice-in-oven/PoolBot
