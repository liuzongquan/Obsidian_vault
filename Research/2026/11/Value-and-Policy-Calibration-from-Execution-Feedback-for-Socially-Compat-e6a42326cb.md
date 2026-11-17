---
title: "Value and Policy Calibration from Execution Feedback for Socially Compatible Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19969"
tags: ["自动驾驶", "世界模型", "社会兼容"]
---

# Value and Policy Calibration from Execution Feedback for Socially Compatible Driving

提出结合想象推演与执行反馈校准的世界模型强化学习框架，无信号路口成功率100%，后车加速度波动降低65.5%。

[阅读原文](https://arxiv.org/abs/2611.19969)

## 内容

arXiv:2611.19969v1 Announce Type: cross
Abstract: Autonomous vehicle (AV) decisions at intersections affect the delay, braking, and motion smoothness of surrounding human-driven vehicles (HDVs). Learning socially compatible behavior requires connecting imagined interaction outcomes with feedback from executed actions. We propose a world-model reinforcement learning framework combines imagined policy improvement with direct value and policy calibration from finalized interactions, balancing AV progress with HDV interaction burden. An interaction-aware latent model supports imagination, while off-policy correction and replay updates enable observed rewards and transitions to supervise both the critic and actor. Simulation experiments at an unsignalized intersection achieve a 100% success and reductions in following-HDV acceleration variation of 65.5% and 44.0% relative to PIWM and DreamerV3, respectively. Ablations identify complementary roles for value calibration in reducing HDV burden and policy calibration in improving passage efficiency. Tests under out-of-distribution traffic shifts further show lower ego jerk and HDV acceleration variation than PIWM at comparable passage times.
