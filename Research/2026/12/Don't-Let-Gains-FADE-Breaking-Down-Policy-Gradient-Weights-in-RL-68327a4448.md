---
title: "Don't Let Gains FADE: Breaking Down Policy Gradient Weights in RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.01490"
tags: ["FADE", "优势函数", "策略梯度"]
---

# Don't Let Gains FADE: Breaking Down Policy Gradient Weights in RL

分析A=c(p)(r-b)型优势函数，指出c控制推理缩放律、b控制训练稳定性，提出自适应调度梯度权重的FADE。

[阅读原文](https://arxiv.org/abs/2607.01490)

## 内容

arXiv:2607.01490v2 Announce Type: replace-cross
Abstract: Reinforcement learning post-training dramatically improves LLM reasoning, but suffers from training instability and diversity collapse. Advantage functions offer an appealing fix: they reshape the training objective, reweight which rollouts drive learning, and are trivial to implement. Yet a proliferation of methods makes it unclear which advantage to use and when. We focus on advantages of the form $A:=c(p)(r-b)$ where $p$ is a problem's average solve rate, $r$ its reward. We show $c$ controls the inference scaling laws of our model and $b$ the stability of training. To maximize both we introduce FADE (Focal Advantage with Dynamic Entropy), a self-adapting advantage that reads training dynamics to schedule the gradient weight automatically.
