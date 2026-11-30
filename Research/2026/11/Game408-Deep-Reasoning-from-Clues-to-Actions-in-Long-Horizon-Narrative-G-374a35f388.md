---
title: "Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35460"
tags: ["Game408", "GameHunter", "叙事推理"]
---

# Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds

构建Game408叙事游戏推理数据集，提出GameHunter，长程任务完成率与动作准确率领先。

[阅读原文](https://arxiv.org/abs/2611.35460)

## 内容

arXiv:2611.35460v1 Announce Type: cross
Abstract: Long-horizon narrative reasoning games require agents to integrate clues, retrieve memories, acquire evidence and advance the story through concrete actions. Reasoning and execution are interdependent during interaction, while a shared outcome signal makes it difficult to distinguish errors in intent from failures in execution. To address this problem, we construct Game408, a dataset for game reasoning that provides fine-grained supervision across 54 games, 408 checkpoints, and over 24K human reasoning and action records. Building on Game408, we introduce GameHunter. Supervised fine-tuning establishes reasoning and action generation, followed by stage-wise decoupling through action bootstrapping to focus on execution. Local distillation on autonomous trajectories then jointly trains reasoning and actions for sustained coordination. Experiments show that GameHunter outperforms general-purpose models and existing game agents in both task completion rate and action selection accuracy on long-horizon reasoning games. Ablations validate the effectiveness of stage-wise decoupling and local distillation for autonomous trajectory generation.
