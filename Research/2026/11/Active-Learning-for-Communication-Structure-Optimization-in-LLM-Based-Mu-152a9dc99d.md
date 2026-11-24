---
title: "Active Learning for Communication Structure Optimization in LLM-Based Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.05703"
tags: ["多智能体通信", "主动学习", "卡尔曼反演"]
---

# Active Learning for Communication Structure Optimization in LLM-Based Multi-Agent Systems

提出基于集成信息论的任务选择框架，用集合卡尔曼反演估计任务信息量，优化LLM多智能体通信结构。

[阅读原文](https://arxiv.org/abs/2605.05703)

## 内容

arXiv:2605.05703v4 Announce Type: replace-cross
Abstract: Optimizing the communication structure of large language model based multi-agent systems (LLM-MAS) has been shown to improve downstream performance and reduce token usage. Existing methods typically train on randomly sampled tasks. We show that this optimization is sensitive to the choice of training tasks: downstream accuracy varies widely across random task sets, and adding more random tasks does not consistently improve it. To actively identify the most valuable tasks from a pool of task-answer pairs, we propose an ensemble-based information-theoretic task selection framework. It estimates task informativeness by how much a candidate task changes the distribution over graph parameters, using ensemble Kalman inversion as an efficient and derivative-free approximation of the Bayesian update. The resulting estimator is especially suitable for black-box and noisy multi-agent systems and remains effective with ensembles much smaller than the parameter dimension. To further reduce the number of tasks whose informativeness must be evaluated, we introduce representative pre-selection and surrogate modeling. We validate the framework in benign and adversarial settings and across multiple task formats. It outperforms random training, demonstrating more effective task selection and greater overall cost efficiency.
