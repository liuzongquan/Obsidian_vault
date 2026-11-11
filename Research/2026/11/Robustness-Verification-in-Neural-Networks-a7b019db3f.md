---
title: "Robustness Verification in Neural Networks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2403.13441"
tags: ["神经网络验证", "鲁棒性", "计算复杂度"]
---

# Robustness Verification in Neural Networks

建立神经网络鲁棒性与最小化问题的形式验证框架，证明分段线性激活下多类问题属于P或NP。

[阅读原文](https://arxiv.org/abs/2403.13441)

## 内容

arXiv:2403.13441v2 Announce Type: replace
Abstract: In this paper we investigate formal verification problems for Neural Network computations. Of central importance will be various robustness and minimization problems such as: Given symbolic specifications of allowed inputs and outputs in form of Linear Programming instances, one question is whether there do exist valid inputs such that the network computes a valid output? And does this property hold for all valid inputs? Do two given networks compute the same function? Is there a smaller network computing the same function?
The complexity of these questions have been investigated recently from a practical point of view and approximated by heuristic algorithms. We complement these achievements by giving a theoretical framework that enables us to interchange security and efficiency questions in neural networks and analyze their computational complexities. We show that the problems are conquerable in a semi-linear setting, meaning that for piecewise linear activation functions and when the sum- or maximum metric is used, most of them are in P or in NP at most.
