---
title: "Warm Starting Neural Dynamics Models From Few Jacobian Samples"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21465"
tags: ["TDec-Init", "雅可比热启动", "基于模型RL"]
---

# Warm Starting Neural Dynamics Models From Few Jacobian Samples

提出TDec-Init，用少量转移雅可比样本分解得到权重与非线性，热启动神经动力学模型，低数据下优于随机初始化。

[阅读原文](https://arxiv.org/abs/2611.21465)

## 内容

arXiv:2611.21465v1 Announce Type: cross
Abstract: Model-based reinforcement learning (MBRL) leverages a model of the environment, used for planning and generating samples without interacting with the real world. Motivated by evidence that informed initialization significantly improves the efficiency of MBRL, we propose TDec-Init, an algorithm to warm-start neural dynamics models using transition Jacobians. Using a decoupling algorithm based on the decomposition of a tensor of stacked Jacobian samples, we recover weights and flexible nonlinearities, and use them to initialize a feedforward neural network. In the low-data regime, we show on several benchmark environments that our approach outperforms random initialization and value training, and either matches or outperforms Sobolev training, while requiring fewer training steps between episodes.
