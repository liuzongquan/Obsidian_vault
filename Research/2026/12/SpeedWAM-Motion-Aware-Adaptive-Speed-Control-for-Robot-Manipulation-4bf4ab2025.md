---
title: "SpeedWAM: Motion-Aware Adaptive Speed Control for Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02078"
tags: ["SpeedWAM", "自适应速度", "机器人操作"]
---

# SpeedWAM: Motion-Aware Adaptive Speed Control for Robot Manipulation

训练速度条件的世界动作模型并按任务上下文选择动作块，RoboTwin任务耗时平均加速1.77倍，真实机器人加速1.67倍。

[阅读原文](https://arxiv.org/abs/2612.02078)

## 内容

arXiv:2612.02078v1 Announce Type: cross
Abstract: World-action models (WAMs) jointly learn robot actions and visual dynamics for manipulation. When trained through imitation, these models can learn to complete tasks successfully but still inherit the slow pace of demonstrations, prolonging task-completion time. Humans adapt their pace to the current task state, combining rapid movements with slower, precise adjustments to complete tasks quickly and successfully. Inspired by this ability, we aim to enable robots to adjust their execution speed during a task. We present SpeedWAM, a framework for reducing task-completion time while maintaining high success rates through motion-aware adaptive speed control. We jointly train a speed-conditioned world-action model on action and video targets sampled from the same demonstrations at different time intervals. During execution, we first generate action chunks under different speed conditions, then compare their proposed motions using task context, including current robot state and execution history, to select one for execution. On RoboTwin, SpeedWAM achieves an average $1.77\times$ speedup in total task-completion time compared with unaccelerated execution of the same model. Compared with using the highest speed condition throughout the task, adaptive control improves success rate by 6.38 percentage points. On real robots, adaptive control achieves an average $1.67\times$ speedup over unaccelerated execution and improves average success rate by 21.67 percentage points compared with using the highest speed condition throughout the task.
