---
title: "ReWorld: Multi-Dimensional Reward Modeling for Embodied Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.12428"
tags: ["ReWorld", "奖励建模", "具身视频生成"]
---

# ReWorld: Multi-Dimensional Reward Modeling for Embodied Video Generation

提出ReWorld多维奖励建模框架，用RL对齐具身视频生成的物理与任务逻辑。

[阅读原文](https://arxiv.org/abs/2601.12428)

## 内容

arXiv:2601.12428v2 Announce Type: replace-cross
Abstract: Current embodied video generation models primarily emphasize visual generative quality while overlooking physical fidelity, dynamic consistency, and task logic, especially for contact-rich manipulation tasks, which limits their applicability to downstream tasks. In this paper, we introduce ReWorld, a framework aimed to employ reinforcement learning to align the video generation with physical realism, task completion capability, embodiment plausibility and visual quality. Specifically, we first construct a large-scale (~235K) video preference dataset and employ it to train a hierarchical reward model designed to capture multi-dimensional reward consistent with human preferences. We further propose a practical alignment algorithm that post-trains flow-based video generators using this reward through a computationally efficient PPO-style algorithm. Comprehensive experiments and theoretical analysis demonstrate that ReWorld significantly improves the physical fidelity, logical coherence, embodiment and visual quality of generated rollouts, outperforming previous methods.
