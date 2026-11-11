---
title: "Learning Perturbation Robust Policies for LLM Agents with Stable Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34064"
tags: ["SPrPO", "扰动鲁棒", "ALFWorld"]
---

# Learning Perturbation Robust Policies for LLM Agents with Stable Optimization

提出SPrPO，在RL中施加自适应敏感度扰动，提升LLM Agent对隐状态噪声、剪枝与量化的鲁棒性。

[阅读原文](https://arxiv.org/abs/2609.34064)

## 内容

arXiv:2609.34064v2 Announce Type: replace-cross
Abstract: Reinforcement learning (RL) has become an effective post-training paradigm for long-horizon large language model (LLM) agents. However, we find that the resulting policies can be sensitive to various policy perturbations, such as hidden-state noise, pruning, and quantization. In this work, we study how to improve perturbation robustness during policy optimization. We first introduce the notion of a perturbation robust policy and analyze conditions under which perturbed policy updates preserve stable monotonic improvement. Based on this analysis, we introduce Stable Perturbation-Robust Policy Optimization (SPrPO), which applies adaptive and sensitivity-aware perturbations during RL training. We evaluate SPrPO on ALFWorld and WebShop and conduct systematic experiments across multiple perturbation types and scales, showing improved perturbation robustness while maintaining stable policy optimization.
