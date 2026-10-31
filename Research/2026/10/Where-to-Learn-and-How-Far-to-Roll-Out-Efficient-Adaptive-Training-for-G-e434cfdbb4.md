---
title: "Where to Learn and How Far to Roll Out: Efficient Adaptive Training for GUI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39251"
tags: ["GUI Agent", "自适应训练", "GRPO"]
---

# Where to Learn and How Far to Roll Out: Efficient Adaptive Training for GUI Agents

提出两阶段自适应训练，在关键检查点做一步RL并扩展rollout，GUI智能体交互减少56-61%。

[阅读原文](https://arxiv.org/abs/2610.39251)

## 内容

arXiv:2610.39251v1 Announce Type: new
Abstract: Trajectory-level GRPO is a common approach for training multi-step GUI agents, but repeatedly rolling out complete trajectories from the task root can be inefficient: task-level rewards provide coarse supervision over which intermediate decisions require improvement, while already-mastered prefixes are repeatedly re-executed before reaching difficult states. We introduce a two-stage adaptive training framework that jointly addresses where to learn and how far to roll out. We first construct reusable intermediate checkpoints from successful expert trajectories and select informative pivots using action disagreement, which measures uncertainty directly from sampled GUI actions. Stage I performs one-step RL at these pivots to improve uncertain local decisions. Stage II then progressively expands policy responsibility through adaptive Local, Suffix, and Root training according to task progress. Recoverable checkpoints enable repeated training from intermediate states without replaying the preceding trajectory. Across MobileGym and CUA-Gym-Hub, our method reduces environment interaction by 56-61% relative to Vanilla GRPO while improving task performance, demonstrating that jointly allocating training across states and rollout ranges can substantially improve GUI-agent RL efficiency.
