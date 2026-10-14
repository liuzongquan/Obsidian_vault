---
title: "Flow Policy Gradients for Robot Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.02481"
tags: ["流匹配策略梯度", "机器人控制", "sim-to-real"]
---

# Flow Policy Gradients for Robot Control

提出流匹配策略梯度方法，绕过似然计算训练更 expressive 机器人控制策略，在腿足、人形跟踪和操作任务及两个机器人sim-to-real上验证。

[阅读原文](https://arxiv.org/abs/2602.02481)

## 内容

arXiv:2602.02481v2 Announce Type: replace-cross
Abstract: Likelihood-based policy gradient methods are the dominant approach for training robot control policies from rewards. These methods rely on differentiable action likelihoods, which constrain policy outputs to simple distributions like Gaussians. In this work, we show how flow matching policy gradients, a recent framework that bypasses likelihood computation, can be made effective for training and finetuning more expressive policies in challenging robot control settings. We introduce an improved objective that enables success in legged locomotion, humanoid motion tracking, and manipulation tasks, as well as robust sim-to-real transfer on two humanoid robots. We then present ablations and analysis on training dynamics. Results show how policies can exploit the flow representation for exploration when training from scratch, as well as improved finetuning robustness over baselines.
