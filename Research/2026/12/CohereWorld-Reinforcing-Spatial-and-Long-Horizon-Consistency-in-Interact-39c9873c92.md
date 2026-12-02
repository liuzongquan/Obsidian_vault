---
title: "CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02452"
tags: ["CohereWorld", "世界模型", "一致性奖励"]
---

# CohereWorld: Reinforcing Spatial and Long-Horizon Consistency in Interactive World Models

提出CohereWorld强化学习后训练框架，用跨动作分支与长程回环一致性奖励提升交互世界模型空间一致性。

[阅读原文](https://arxiv.org/abs/2612.02452)

## 内容

arXiv:2612.02452v1 Announce Type: new
Abstract: Interactive video world models often struggle to preserve scene identity and geometry across viewpoint changes and extended exploration. We present CohereWorld, a reinforcement learning post-training framework that introduces two complementary rewards for spatial and long-horizon consistency. The Cross-Action Branch Consistency Reward aligns jointly visible scene content across noise-matched action branches from a shared history, while the Long-Horizon Loop Consistency Reward evaluates scene recovery at pose-matched revisits along closed camera trajectories. Both rewards combine semantic and geometric feedback, with cross-action supervision additionally anchoring information preservation to the last history observation. Together with action-following and visual-quality feedback, they form a three-level reward framework. Stagewise reward training progresses from action-and-quality warm-up to cross-action training and then loop training, with no reward evaluation or optimization at inference. We further introduce CohereBench and the accompanying CohereData to support consistency training and evaluate cross-action scene preservation and single- and repeated-loop consistency over short, medium, and long horizons. Experiments demonstrate leading cross-action and loop consistency on CohereBench and improved subject and background consistency on VBench. Systematic ablations validate the benefits of our consistency rewards and stagewise training.
