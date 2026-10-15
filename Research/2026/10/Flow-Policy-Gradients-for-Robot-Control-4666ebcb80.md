---
title: "Flow Policy Gradients for Robot Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.02481"
tags: ["流匹配", "策略梯度", "人形机器人"]
---

# Flow Policy Gradients for Robot Control

改进流匹配策略梯度目标，在腿部运动、人形动作跟踪与操作任务中成功训练并实现sim-to-real。

[阅读原文](https://arxiv.org/abs/2602.02481)

## 内容

arXiv:2602.02481v2 Announce Type: replace-cross
Abstract: Likelihood-based policy gradient methods are the dominant approach for training robot control policies from rewards. These methods rely on differentiable action likelihoods, which constrain policy outputs to simple distributions like Gaussians. In this work, we show how flow matching policy gradients, a recent framework that bypasses likelihood computation, can be made effective for training and finetuning more expressive policies in challenging robot control settings. We introduce an improved objective that enables success in legged locomotion, humanoid motion tracking, and manipulation tasks, as well as robust sim-to-real transfer on two humanoid robots. We then present ablations and analysis on training dynamics. Results show how policies can exploit the flow representation for exploration when training from scratch, as well as improved finetuning robustness over baselines.
