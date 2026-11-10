---
title: "Accelerated Reinforcement Learning for Soft Robotics: Hours Instead of Years"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11718"
tags: ["软体机器人", "aSSM降维", "强化学习"]
---

# Accelerated Reinforcement Learning for Soft Robotics: Hours Instead of Years

用6924参数的多项式aSSM约简模型作RL训练环境，3小时训练策略真机零微调部署，跟踪误差比RNN/Transformer基线低40%。

[阅读原文](https://arxiv.org/abs/2611.11718)

## 内容

arXiv:2611.11718v1 Announce Type: cross
Abstract: Reinforcement learning (RL) requires large amounts of interaction data or a reliable simulator, both hard to obtain for nonlinear soft robotic hardware. Recent work shows that a time-scale separation inherent to soft robot dynamics justifies their reduction to low-dimensional invariant manifolds, known as adiabatic spectral submanifolds (aSSMs). We demonstrate that an aSSM-reduced model, a simple polynomial ordinary differential equation learned purely from pre-collected data, can serve as an RL training environment. On a pneumatically actuated soft arm, we train a trajectory-tracking policy in 3 hours on a six-dimensional aSSM-reduced model and deploy it without fine-tuning, whereas reproducing this policy training extrapolates to 3 years of hardware interaction. Our policy tracks dynamic targets with 40% lower error than otherwise identical policies trained on a 4.8-million-parameter recurrent neural network (RNN) or a 1.7-million-parameter transformer, which take 13 and 100 hours to identify, against 5 minutes for our mathematically justified 6,924-parameter model.
