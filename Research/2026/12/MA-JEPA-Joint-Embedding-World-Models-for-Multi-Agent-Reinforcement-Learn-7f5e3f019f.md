---
title: "MA-JEPA: Joint-Embedding World Models for Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.33563"
tags: ["MA-JEPA", "多智能体RL", "世界模型"]
---

# MA-JEPA: Joint-Embedding World Models for Multi-Agent Reinforcement Learning

提出联合嵌入预测世界模型MA-JEPA，在潜空间预测下一观测嵌入，八个星际争霸多智能体任务中七个超过无模型基线。

[阅读原文](https://arxiv.org/abs/2609.33563)

## 内容

arXiv:2609.33563v3 Announce Type: replace-cross
Abstract: World models can improve sample efficiency in reinforcement learning by training policies on imagined trajectories, but their effectiveness depends on learning representations that preserve the information needed for prediction and control. We introduce MA-JEPA, a joint-embedding predictive world model for multi-agent reinforcement learning under centralized training and decentralized execution. Rather than reconstructing observations, MA-JEPA learns latent dynamics by predicting future observation embeddings. During centralized training, a joint predictor uses all agents' local states and actions to predict each agent's next observation embedding, which is combined with that agent's independently maintained local dynamics to construct the next state used by its policy. On eight StarCraft Multi-Agent Challenge tasks, we match or exceed the strongest model-based comparator mean win rate on four maps and outperform the strongest model-free baseline on seven of eight maps, demonstrating that joint-embedding prediction can support effective multi-agent control without observation reconstruction.
