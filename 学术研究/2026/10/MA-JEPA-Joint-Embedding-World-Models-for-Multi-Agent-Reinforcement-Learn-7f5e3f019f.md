---
title: "MA-JEPA: Joint-Embedding World Models for Multi-Agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.33563"
tags: ["MA-JEPA", "世界模型", "多智能体RL"]
---

# MA-JEPA: Joint-Embedding World Models for Multi-Agent Reinforcement Learning

提出MA-JEPA，用自监督联合嵌入预测替代观测重建，在SMAC八个地图中四个匹配或超过最强已报告均值胜率。

[阅读原文](https://arxiv.org/abs/2609.33563)

## 内容

arXiv:2609.33563v2 Announce Type: replace-cross
Abstract: World models improve sample efficiency by training policies on imagined trajectories, but their usefulness depends on learning representations that capture the information needed for future control. We study whether self-supervised joint-embedding prediction (JEPA) can provide this learning signal for multi-agent reinforcement learning. We introduce MA-JEPA, a stochastic world model that replaces observation reconstruction with prediction of target representations, enabling model-based multi-agent reinforcement learning with centralized training and decentralized execution. A categorical latent state and a causal Transformer are trained with posterior and action-conditioned dynamics prediction objectives and are then used for actor-critic learning from latent imagination. A training-only joint predictor conditions on all agents' local states and actions to predict each agent's next local observation embedding. These predictions are passed through the same local posterior used during real interaction with a centralized critic that is used only for value learning, with execution remaining decentralized. Our experiments show that this architecture performs strongly on SMAC, matching or exceeding the strongest reported comparator mean win rate on four of eight evaluated maps.
