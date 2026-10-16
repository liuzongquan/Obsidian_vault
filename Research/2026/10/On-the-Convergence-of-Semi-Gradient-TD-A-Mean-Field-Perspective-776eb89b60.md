---
title: "On the Convergence of Semi-Gradient TD: A Mean Field Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20014"
tags: ["半梯度TD", "平均场", "收敛性"]
---

# On the Convergence of Semi-Gradient TD: A Mean Field Perspective

在平均场下分析半梯度TD，证明熵诱导松弛下指数收敛到唯一不动点。

[阅读原文](https://arxiv.org/abs/2610.20014)

## 内容

arXiv:2610.20014v1 Announce Type: cross
Abstract: Semi-gradient temporal-difference learning is a core algorithmic component of reinforcement learning, but bootstrapping with function approximation generally induces a non-conservative vector field and can lead to instability. We analyze this effect for two-layer neural networks in the mean-field regime and identify a simple stability mechanism in which entropy-induced relaxation dominates the sensitivity of the moving bootstrap target. Under this condition, we prove exponential convergence to a unique fixed point and quantify its bias relative to the unregularized Bellman solution. We also show that the same mechanism extends to entropy-regularized off-policy control through soft Q-learning.
