---
title: "Demonstration-Free Skill Composition for Navigation and Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25462"
tags: ["技能组合", "分层强化学习", "导航操作"]
---

# Demonstration-Free Skill Composition for Navigation and Manipulation

评估无演示的分层强化学习流程，在MiniGrid导航与机械臂操作中复用技能并优于平坦基线。

[阅读原文](https://arxiv.org/abs/2611.25462)

## 内容

arXiv:2611.25462v1 Announce Type: cross
Abstract: Hierarchical reinforcement learning enables sequential tasks to be represented as compositions of separately trained skills. This paper evaluates demonstration-free hierarchical pipelines for MiniGrid navigation and robotic manipulation, comparing their training requirements and task performance with flat reinforcement learning baselines. The evaluation concerns complete pipelines with task-specific observation, reward and control structures. In navigation, two parameterised skills are reused across unseen FourRooms layouts under manually specified high-level plans. In manipulation, reaching, grasp alignment and lifting are trained separately, with downstream skills initialised from states collected during predecessor rollouts. Across unseen navigation layouts, the hierarchical pipeline substantially outperforms the evaluated flat DQN baselines while requiring fewer training interactions. In manipulation, the hierarchical chain requires fewer training steps than flat SAC and exhibits lower observed variation across seeds. The frozen Pick and Lift skills are further reused for stacking by training an additional Place skill.
