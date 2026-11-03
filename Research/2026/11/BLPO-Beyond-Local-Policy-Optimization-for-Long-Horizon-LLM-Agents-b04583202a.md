---
title: "BLPO: Beyond-Local Policy Optimization for Long-Horizon LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03005"
tags: ["BLPO", "长程智能体", "跨任务优势"]
---

# BLPO: Beyond-Local Policy Optimization for Long-Horizon LLM Agents

提出BLPO从跨任务共享经验估计任务进度优势，在ALFWorld与WebShop上提升1.5B/7B策略成功率。

[阅读原文](https://arxiv.org/abs/2611.03005)

## 内容

arXiv:2611.03005v1 Announce Type: new
Abstract: Long-horizon tasks require large language model (LLM) agents to coordinate interdependent actions, a capability central to automating complex workflows. Stepwise group-based reinforcement learning provides finer credit than trajectory-level supervision, but reliable comparisons must account for differences in interaction history. Enforcing this consistency within the limited rollouts of each task can leave insufficient support for estimating action preferences. We propose Beyond-Local Policy Optimization (BLPO), which estimates task-progress advantages from experience shared across tasks and training updates. We summarize trajectory prefixes into task-progress states and abstract actions by their function, allowing corresponding decisions from different tasks to contribute to shared estimates. To control bias and noise from heterogeneous tasks, we accumulate context-relative returns in a global memory with balanced aggregation and reliability weighting. These global advantages complement local comparisons over normalized actions and trajectory-level credit without a learned critic or additional rollouts. Experiments on ALFWorld and WebShop with 1.5B and 7B policies show improved task success over the evaluated baselines under matched training budgets. Further analyses show faster learning and shorter trajectories with little computational overhead.
