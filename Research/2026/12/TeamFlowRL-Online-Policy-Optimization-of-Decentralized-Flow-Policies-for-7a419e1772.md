---
title: "TeamFlowRL: Online Policy Optimization of Decentralized Flow Policies for Multi-Agent Coordination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32645"
tags: ["TeamFlowRL", "flow策略", "多智能体"]
---

# TeamFlowRL: Online Policy Optimization of Decentralized Flow Policies for Multi-Agent Coordination

提出两阶段框架TeamFlowRL，在完整去噪轨迹上做团队策略优化，51个配置平均归一化得分提升47.3%。

[阅读原文](https://arxiv.org/abs/2611.32645)

## 内容

arXiv:2611.32645v2 Announce Type: replace-cross
Abstract: Complex cooperative tasks require coordinated multi-agent behavior. Offline generative policies learn expressive cooperative behaviors from trajectories but remain limited by fixed datasets. Online reinforcement learning can improve them through environment interaction. However, fine-tuning flow policies is difficult because action likelihoods are hard to compute. We propose TeamFlowRL, a two-stage framework that pretrains multi-agent flow policies offline and fine-tunes them online. We formulate team policy optimization over the complete denoising trajectories of decentralized flow policies, avoiding intractable action likelihoods. The resulting objective weights each agent's trajectory ratio with a shared team advantage and clips each ratio separately, aligning local policy updates with the common team return. Across 51 paired configurations in seven simulation groups, TeamFlowRL improves every offline initialization, with a 47.3% average gain in normalized score. It also achieves 33.1% higher average success under exploration noise than Gaussian-policy fine-tuning across 6 bimanual tasks.
