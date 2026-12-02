---
title: "DexWAC: A Unified World-Actor-Critic Model for Dexterous Robot Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32654"
tags: ["DexWAC", "世界-动作-评论家", "灵巧操作"]
---

# DexWAC: A Unified World-Actor-Critic Model for Dexterous Robot Manipulation

提出统一世界模型、动作与评论家的DexWAC，在单阶段预训练中联合学习并预测动作块端点状态与奖励，真机两任务平均成功率75%。

[阅读原文](https://arxiv.org/abs/2611.32654)

## 内容

arXiv:2611.32654v2 Announce Type: replace-cross
Abstract: Robot demonstrations provide more than actions to imitate: they reveal how actions change the world and how those changes contribute to task success. Recent world-action models (WAMs) extend vision-language-action (VLA) models by jointly predicting actions and future observations, yet this predictive ability serves only as an auxiliary loss for policy learning. Meanwhile, most policy improvement methods learn dynamics and values in separate models, increasing training overhead and limiting representation sharing between these complementary objectives. We introduce DexWAC, a unified world-actor-critic model that jointly learns an actor, an action-conditioned world model, and a bootstrapped critic in a single robot pretraining stage. Our key insight is that visual prediction encourages control-relevant features, while value supervision promotes task-relevant representations; together, they shape a representation suited to policy learning. Built on an image-editing backbone, DexWAC predicts, for each action chunk, the visual latent and proprioception at its endpoint together with its reward and continuation, so the world model alone efficiently yields complete imagined transitions without generating intermediate video frames. After adapting the world model and critic on real rollouts, we improve the pretrained actor through either critic-guided best-of-N selection and PPO on imagined rollouts. DexWAC surpasses the large-scale pretrained VLA and WAM baselines in simulation and achieves 75% average success on two real-world tasks, compared with 45% for pi\_0.5. Its world model is more accurate and faster than video-based baselines, and ablations confirm that learning dynamics and value together improves the policy.
