---
title: "Constrained Multi-Agent Reinforcement Learning in Imagination"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21319"
tags: ["CA-MAMBA", "多智能体RL", "世界模型"]
---

# Constrained Multi-Agent Reinforcement Learning in Imagination

提出在世界模型中预测代价的约束多智能体RL方法CA-MAMBA，在SMAC上交互量仅为基线1/10至1/20。

[阅读原文](https://arxiv.org/abs/2610.21319)

## 内容

arXiv:2610.21319v1 Announce Type: new
Abstract: Predicting cost in a multi-agent world model moves most constrained policy updates into imagination: the stronger model-free baseline needs $10$ to $20$ times CA-MAMBA's interactions on the median SMAC configuration, and CA-MAMBA earns $2.8$ to $12$ times the baselines' MAMuJoCo reward at equal budget. In controlled tests on one task per benchmark, pricing the model's cost advantages at parity more than halves a cost-blind learner's cost and meets a tight continuous-control limit the learned multiplier misses, suggesting the model's cost estimates are not the bottleneck.
