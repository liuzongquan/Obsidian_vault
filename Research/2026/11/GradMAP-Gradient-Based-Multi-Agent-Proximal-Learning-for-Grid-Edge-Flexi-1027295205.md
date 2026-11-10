---
title: "GradMAP: Gradient-Based Multi-Agent Proximal Learning for Grid-Edge Flexibility"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.24549"
tags: ["GradMAP", "多智能体", "配电网"]
---

# GradMAP: Gradient-Based Multi-Agent Proximal Learning for Grid-Edge Flexibility

提出GradMAP，用可微电网环境与隐式微分训练无通信智能体，15分钟训练1000个智能体。

[阅读原文](https://arxiv.org/abs/2604.24549)

## 内容

arXiv:2604.24549v2 Announce Type: replace-cross
Abstract: Coordinating large populations of grid-edge devices requires learning methods that remain decentralised in deployment while still respecting three-phase AC distribution-network constraints. This paper proposes gradient-based multi-agent proximal learning (GradMAP) to address this challenge. GradMAP trains independent neural network policies for each agent that makes online decisions without communication. During offline training, GradMAP embeds a differentiable power grid environment and uses implicit differentiation to propagate exact AC power flow gradients. To speed up training while maintaining performance, GradMAP reuses expensive environment gradients through a proximal surrogate within a trust region defined in the more direct policy-output space, instead of the probability distribution space used in PPO. Using a single workstation-class NVIDIA RTX PRO 5000 Blackwell GPU with 48~GB of memory, GradMAP trains 1,000 agents on the IEEE123 network in 15 minutes and 100,000 agents on the IEEE8500 network in 40 minutes, without parameter sharing. In both cases, GradMAP achieve the lowest mean daily maximum voltage violation and the lowest energy cost among all evaluated methods, including standard multi-agent reinforcement learning methods and gradient-based learning methods extended to the multi-agent setting by us. The training time to convergence is also the lowest, with a 5x to more than 10x training speedup compared to other methods.
