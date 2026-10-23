---
title: "Subgoal-aware Memory Graph for GUI Agent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31307"
tags: ["子目标记忆图", "GUI智能体", "SPA-Bench"]
---

# Subgoal-aware Memory Graph for GUI Agent

将历史轨迹蒸馏为子目标级记忆图以支持跨任务复用，SPA-Bench成功率提升11.11%。

[阅读原文](https://arxiv.org/abs/2610.31307)

## 内容

arXiv:2610.31307v1 Announce Type: new
Abstract: GUI agents aim to automate complex user tasks by interacting with mobile interfaces, but ef- fective decision-making in long-horizon set- tings requires reusing prior experience rather than relying solely on the environment ob- servations. Existing memory-based methods typically store experience either at the single- action level or as entire trajectories. Single- step actions are often too fine-grained to carry meaningful semantics, since the success of an individual action does not necessarily imply progress towards the overall goal. In contrast, whole trajectories are often too coarse-grained and difficult to reuse across different tasks. We propose a subgoal-aware memory graph that distils past trajectories into structured, reusable evidence at the level of subgoals. We define a subgoal as consecutive actions shar- ing a single intent, the granularity at which progress toward the task becomes meaning- ful. To reduce redundancy and support cross- task reuse, we organise subgoal experiences as nodes in a graph, where related memories can be merged, extended, and retrieved based on the environment observation. On SPA-Bench, our method improves success rate by 11.11% over the baseline.
