---
title: "Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36916"
tags: ["CoDance", "物理推理", "视频生成RL"]
---

# Aligning Physical Reasoning and Video Generation via Coupled Reinforcement Learning

CoDance用耦合强化学习联合优化视觉语言推理器与流式视频生成器，提升物理一致性和下游规划。

[阅读原文](https://arxiv.org/abs/2611.36916)

## 内容

arXiv:2611.36916v1 Announce Type: new
Abstract: Image-to-video models can produce visually realistic videos, which, yet, often violate the physical constraints of motion and interactions. This is harmful for the downstream embodied prediction and planning. Recent remedies focus on reasoning-based prompt refinement or post-training of the video generator, which are, arguably, sub-optimal. This paper proposes to jointly optimizing the reasoning and generation parts of the image-to-video models to exhaustively infer physical dynamics and realize them in the generated videos. The resultant CoDance framework accomplish the joint optimization in a unified reinforcement learning procedure, dubbed CoDanceRL. Concretely, CoDanceRL couples the updates of a vision-language reasoner and a flow-based video generator through shared physical feedback, combining Coupled Policy Optimization, Physics-Aware Feedback, and Hierarchical Reward Normalization. As a result, CoDance achieves an IQ-Score of 48.3 on Physics-IQ Verified. On RBench, it achieves an average embodied video generation score of 67.9. For closed-loop action planning with the video model frozen, CoDance achieves an average success rate of 41.5% across two WorldArena tasks. CoDance outperforms all compared models across these evaluations, demonstrating improved physical consistency and the utility for downstream action planning.
