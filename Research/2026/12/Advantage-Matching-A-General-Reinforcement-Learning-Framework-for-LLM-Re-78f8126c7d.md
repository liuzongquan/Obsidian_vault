---
title: "Advantage Matching: A General Reinforcement Learning Framework for LLM Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38931"
tags: ["Advantage Matching", "强化学习", "LLM推理"]
---

# Advantage Matching: A General Reinforcement Learning Framework for LLM Reasoning

提出Advantage Matching框架，对齐策略比与软优势，实现无critic的轨迹级强化学习训练。

[阅读原文](https://arxiv.org/abs/2611.38931)

## 内容

arXiv:2611.38931v1 Announce Type: new
Abstract: Reinforcement learning (RL) has emerged as a promising paradigm for improving reasoning in large language models (LLMs), enabling models to optimize full reasoning trajectories using task-level feedback. However, existing RL-based approaches suffer from several limitations, including reliance on surrogate objectives and approximate advantage estimators, token-level optimization that overlooks trajectory-level dependencies, and predominantly on-policy training that restricts the utilization of offline data. We introduce \textbf{Advantage Matching}, a general framework for KL-regularized RL that leverages the principled relationship between the policy ratio and the soft advantage to learn the optimal policy by aligning the two quantities. Our formulation yields a family of stable and flexible objectives that support critic-free optimization, trajectory-level reasoning, and seamless integration of off-policy and offline data. Empirical results on diverse mathematical reasoning and code generation benchmarks and model families show improvements in performance of our method compared to existing baselines.
