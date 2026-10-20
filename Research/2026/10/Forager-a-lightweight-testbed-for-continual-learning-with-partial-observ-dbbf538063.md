---
title: "Forager: a lightweight testbed for continual learning with partial observability in RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.01131"
tags: ["Forager", "持续强化学习", "部分可观测"]
---

# Forager: a lightweight testbed for continual learning with partial observability in RL

提出轻量部分可观测持续强化学习环境Forager，揭示当前智能体的可塑性损失与状态构建价值。

[阅读原文](https://arxiv.org/abs/2605.01131)

## 内容

arXiv:2605.01131v2 Announce Type: replace-cross
Abstract: In continual reinforcement learning (CRL), good performance requires never-ending learning, acting, and exploration in a big, partially observable world. Most CRL experiments have focused on loss of plasticity---the inability to keep learning---in one-off experiments where some unobservable non-stationarity is added to classic fully observable MDPs. Further, these experiments rarely consider the role of partial observability and the importance of CRL agents that use memory or recurrence. One potential reason for this focus on mitigating loss of plasticity without considering partial observability is that many partially-observable CRL environments are prohibitively expensive. In this paper, we introduce Forager, a lightweight partially-observable CRL environment with a constant memory footprint. We provide a set of experiments and sample tasks demonstrating that Forager is challenging for current CRL agents and yet also allows for in-depth study of those agents. We demonstrate that agents exhibit loss of plasticity, proposed mitigations can help, but that most useful is to leverage state construction. We conclude with a variant of Forager that generates an unending stream of new tasks to learn that clearly highlights the limitations of current CRL agents.
