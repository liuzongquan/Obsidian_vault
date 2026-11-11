---
title: "Reinforcement Learning over Patient Trajectories for Clinical Reasoning in EHR Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.12277"
tags: ["EHR基础模型", "强化学习微调", "临床推理"]
---

# Reinforcement Learning over Patient Trajectories for Clinical Reasoning in EHR Foundation Models

将EHR基础模型视为患者轨迹生成策略做RL微调，设计时间感知奖励，提升临床预测与跨任务迁移。

[阅读原文](https://arxiv.org/abs/2609.12277)

## 内容

arXiv:2609.12277v2 Announce Type: replace-cross
Abstract: Electronic health record (EHR) foundation models trained on longitudinal patient trajectories have demonstrated strong performance across diverse clinical prediction tasks. However, their clinical reasoning capabilities remain constrained by next-token prediction on limited and incomplete EHR data. To address this, we propose a reinforcement learning (RL) fine-tuning framework that treats EHR foundation models as generative policies over patient trajectories. We formulate common clinical prediction problems (e.g., hospital readmission) as event-conditioned, time-windowed reasoning tasks. We then design time-aware, rollout-sensitive rewards to account for finite rollout lengths and temporally inconclusive outcomes. We find that RL fine-tuning consistently improves over pre-trained backbones and strong baselines. Notably, it enables smaller models to match larger pre-trained models in data-limited regimes and induces positive transfer across tasks. Further analysis shows that RL fine-tuned models generate trajectories with stronger structural and semantic alignment to ground truth and greater downstream utility.
