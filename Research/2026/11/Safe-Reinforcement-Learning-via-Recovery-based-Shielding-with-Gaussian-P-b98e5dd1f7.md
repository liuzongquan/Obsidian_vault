---
title: "Safe Reinforcement Learning via Recovery-based Shielding with Gaussian Process Dynamics Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.12444"
tags: ["安全RL", "GP盾牌", "恢复策略"]
---

# Safe Reinforcement Learning via Recovery-based Shielding with Gaussian Process Dynamics Models

提出基于恢复的盾牌框架，结合备用策略与高斯过程不确定性预测安全约束违反，在连续控制环境中实现严格安全合规。

[阅读原文](https://arxiv.org/abs/2602.12444)

## 内容

arXiv:2602.12444v3 Announce Type: replace-cross
Abstract: Reinforcement learning (RL) is a powerful framework for optimal decision-making and control but often lacks provable guarantees for safety-critical applications. In this paper, we introduce a novel recovery-based shielding framework that enables safe RL with a provable safety lower bound for unknown and non-linear continuous dynamical systems. The proposed approach integrates a backup policy (shield) with the RL agent, leveraging Gaussian process (GP) based uncertainty quantification to predict potential violations of safety constraints, dynamically recovering to safe trajectories only when necessary. Experience gathered by the 'shielded' agent is used to construct the GP models, with policy optimization via internal model-based sampling - enabling unrestricted exploration and sample efficient learning, without compromising safety. Empirically our approach demonstrates strong performance and strict safety-compliance on a suite of continuous control environments.
