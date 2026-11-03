---
title: "SCOUT: Planning under Occlusion via Object-Centric World Model Rollouts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01600"
tags: ["SCOUT", "遮挡规划", "世界模型"]
---

# SCOUT: Planning under Occlusion via Object-Centric World Model Rollouts

提出SCOUT遮挡感知规划框架，用物体中心世界模型与MCTS评估LLM候选动作，在杂乱场景中优于VLA。

[阅读原文](https://arxiv.org/abs/2611.01600)

## 内容

arXiv:2611.01600v1 Announce Type: cross
Abstract: Robots manipulating in cluttered spaces must often plan from partial views where foreground objects occlude the target, surrounding geometry, and usable free space. Reactive policies often miss these hidden constraints, while exhaustive search becomes computationally prohibitive in dense clutter. We present SCOUT, an occlusion-aware planning framework that bridges high-level deliberation with grounded physical rollouts. SCOUT leverages an object-centric scene representation to reconstruct hidden geometry and derive a relational planning state capturing blocker hierarchies and accessibility corridors. To navigate the vast action space in clutter, an LLM proposes structured action candidates which are then rigorously evaluated via Monte Carlo Tree Search (MCTS) using a learned action-conditioned world model. Evaluations on 'Reveal' and 'Placement' tasks show that SCOUT outperforms Vision-Language-Action (VLA) policies, embodied agents, and 3D world models, with significant gains in long-horizon tasks requiring reasoning over occluded geometry. We further validate the framework's robustness through real-world robotic manipulation in a cluttered shelf environment.
