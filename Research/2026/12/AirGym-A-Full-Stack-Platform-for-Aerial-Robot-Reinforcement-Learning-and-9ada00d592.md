---
title: "AirGym: A Full-Stack Platform for Aerial Robot Reinforcement Learning and Sim-to-Real Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.15129"
tags: ["AirGym", "无人机RL", "Sim-to-Real"]
---

# AirGym: A Full-Stack Platform for Aerial Robot Reinforcement Learning and Sim-to-Real Transfer

开源AirGym全栈平台，打通无人机强化学习训练、机载推理与sim-to-real部署。

[阅读原文](https://arxiv.org/abs/2504.15129)

## 内容

arXiv:2504.15129v3 Announce Type: replace-cross
Abstract: Deep reinforcement learning enables agile quadrotor flight, but sim-to-real deployment remains engineering-intensive because training, control, inference, and deployment tools are fragmented. We present AirGym, an open-source full-stack platform that integrates an Isaac Gym-based benchmark module spanning multiple tasks with PX4-aligned parallel control, onboard inference, command bridging, and physical deployment. The benchmark ranges from low-level control to end-to-end visual decision making. AirGym also distills practical findings on control abstraction, reward design, and domain randomization. Its parallel controller matches the native PX4 inner loop implementation, with maximum errors below $\text{10}^{-\text{5}}$. In physical quadrotor tests, domain randomization reduced outdoor tracking error by up to $\text{41}\%$, while dynamic-obstacle avoidance achieved a success rate above $\text{90}\%$ for objects thrown at $\text{10}\text{--}\text{15}\,\text{m}\cdot \text{s}^{-\text{1}}$. AirGym provides a cohesive workflow for rapid training, reproducible evaluation, and practical sim-to-real transfer.
