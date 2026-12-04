---
title: "WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06185"
tags: ["WAX", "跨具身学习", "世界动作表示"]
---

# WAX: Grounding World-Action Representation for Cross-Embodiment Robot Learning

提出WAX以任务空间运动统一动作表示、以视觉上下文约束动力学预测，用约1万小时人类数据与250小时机器人数据训练，在夹爪与灵巧手操作基准上有效。

[阅读原文](https://arxiv.org/abs/2612.06185)

## 内容

arXiv:2612.06185v1 Announce Type: cross
Abstract: Cross-embodiment learning enables robot models to benefit from a broader range of manipulation experience from humans and diverse robots. However, differences in action spaces and motion patterns make it challenging to learn shared representations across embodiments. Grounding shared world-action representations therefore requires establishing comparable motion semantics while accounting for embodiment-related differences in visual dynamics. We present WAX, a world-action model that grounds shared action representations in task-space motion and dynamics learning in visual context. For action grounding, a staged training procedure first learns shared end-effector motion from human and robot data, then introduces embodiment-specific joint supervision during adaptation while retaining task-space supervision. For dynamics grounding, a compact visual context representation conditions future video prediction on motion trends and embodiment-related motion patterns. Directed video-to-action attention further makes predicted future features available for action generation. We train WAX on about 10,000 hours of human data and only 250 hours of robot data. Evaluations on diverse benchmarks demonstrate its effectiveness across gripper and dexterous-hand manipulation. Comprehensive ablations demonstrate the benefits of grounding dynamics learning in visual context and action representations in shared task-space motion, and validate the staged training design.
