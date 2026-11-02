---
title: "Fully Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.22442"
tags: ["SOReL", "离线强化学习", "超参选择"]
---

# Fully Offline Reinforcement Learning

SOReL用贝叶斯模型动力学后验估计策略价值并完全离线选超参，TOReL推广到任意离线RL算法，并给出极小极大最优速率。

[阅读原文](https://arxiv.org/abs/2505.22442)

## 内容

arXiv:2505.22442v4 Announce Type: replace-cross
Abstract: Offline RL (ORL) promises safe and sample-efficient deployment but existing methods rely on undocumented online interactions for hyperparameter tuning and lack reliable fully offline estimates of initial online performance. We introduce SOReL, a fully offline Bayesian model-based RL method that learns a posterior over dynamics, estimates policy value via predictive uncertainty, and enables complete offline hyperparameter selection. We further propose TOReL, which extends this tuning framework to arbitrary model-free and model-based ORL algorithms. We provide a regret analysis showing that Bayesian offline RL achieves the minimax-optimal parametric rate under standard regularity conditions. Together, our methods establish a practical and theoretically grounded framework for fully offline RL.
