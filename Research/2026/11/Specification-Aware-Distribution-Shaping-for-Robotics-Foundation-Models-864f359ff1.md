---
title: "Specification-Aware Distribution Shaping for Robotics Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.17969"
tags: ["STL约束", "机器人基础模型", "动作分布"]
---

# Specification-Aware Distribution Shaping for Robotics Foundation Models

提出规范感知动作分布优化框架，在不改机器人基础模型参数下，通过前向动力学推理满足STL时空约束，并在仿真多环境验证。

[阅读原文](https://arxiv.org/abs/2603.17969)

## 内容

arXiv:2603.17969v2 Announce Type: replace-cross
Abstract: Robotics foundation models have demonstrated strong capabilities in executing natural language instructions across diverse tasks and environments. However, they remain largely data-driven and lack formal guarantees on constraint satisfaction during deployment. In practice, robots often need to comply with operational constraints involving rich spatio-temporal requirements such as time-bounded goal visits, sequential objectives, and persistent safety conditions. In this work, we propose a specification-aware action distribution optimization framework that enforces a broad class of Signal Temporal Logic (STL) constraints during execution of a pretrained robotics foundation model without modifying its parameters. At each decision step, the method computes a minimally modified action distribution that satisfies a hard STL feasibility constraint by reasoning over the remaining horizon using forward dynamics propagation. We validate the proposed framework in simulation using state-of-the-art robotics foundation models across multiple environments and complex specifications.
