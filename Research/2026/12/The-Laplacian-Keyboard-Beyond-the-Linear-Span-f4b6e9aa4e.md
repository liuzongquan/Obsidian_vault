---
title: "The Laplacian Keyboard: Beyond the Linear Span"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.07730"
tags: ["拉普拉斯键盘", "行为基", "元策略"]
---

# The Laplacian Keyboard: Beyond the Linear Span

提出拉普拉斯键盘，用特征向量构造行为基并由元策略拼接，突破零样本线性跨度限制。

[阅读原文](https://arxiv.org/abs/2602.07730)

## 内容

arXiv:2602.07730v3 Announce Type: replace-cross
Abstract: Across scientific disciplines, Laplacian eigenvectors serve as a fundamental basis for simplifying complex systems, from signal processing to quantum mechanics. In reinforcement learning (RL), they similarly form a basis over the state space, enabling reward functions to be approximated by projection onto a small set of eigenvectors. This projection makes zero-shot control possible, but it also imposes a fundamental limitation: the induced policies are only as expressive as the linear span of the chosen eigenvectors. We introduce the Laplacian Keyboard (LK), a hierarchical framework that goes beyond this linear span. LK constructs a task-agnostic library of behaviors from these eigenvectors, forming a behavior basis guaranteed to contain the optimal policy for any reward within the linear span. A meta-policy learns to stitch these behaviors dynamically, enabling efficient learning of policies outside the original linear constraints. We bound the value-function error incurred by approximating rewards with a finite Laplacian basis. Empirically, LK improves over the zero-shot solution and is more sample efficient than standard RL methods.
