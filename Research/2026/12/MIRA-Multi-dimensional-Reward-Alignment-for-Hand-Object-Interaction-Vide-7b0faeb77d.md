---
title: "MIRA: Multi-dimensional Reward Alignment for Hand-Object Interaction Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39679"
tags: ["MIRA", "手物交互", "视频生成"]
---

# MIRA: Multi-dimensional Reward Alignment for Hand-Object Interaction Video Generation

提出MIRA首个面向手物交互视频生成的RL后训练框架，联合2D、3D、4D奖励并构造高置信偏好对。

[阅读原文](https://arxiv.org/abs/2611.39679)

## 内容

arXiv:2611.39679v1 Announce Type: new
Abstract: Hand-object interaction (HOI) video generation requires visual quality, 3D spatial consistency, and physically plausible motion. Existing methods often rely on additional interaction conditions that are difficult to obtain at inference time, while RL-based approaches lack effective constraints on 3D interactions and dynamic scenes. To address these limitations, we propose MIRA, to the best of our knowledge, the first RL post-training framework for HOI video generation that jointly leverages 2D, 3D, and 4D rewards. Specifically, the 2D reward evaluates visual quality and semantic consistency, the 3D reward measures cross-view geometric consistency, and the 4D reward captures hand motion consistency and dynamic scene-structure consistency over time. Furthermore, we introduce rank-based preference assignment and multi-dimensional consensus filtering to construct high-confidence preference pairs for RL post-training. Experiments across multiple datasets demonstrate that MIRA achieves state-of-the-art performance on test splits without additional inference-time overhead.
