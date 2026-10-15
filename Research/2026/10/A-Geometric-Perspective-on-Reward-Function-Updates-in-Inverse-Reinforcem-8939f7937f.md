---
title: "A Geometric Perspective on Reward Function Updates in Inverse Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14041"
tags: ["逆强化学习", "占用空间几何", "镜像下降"]
---

# A Geometric Perspective on Reward Function Updates in Inverse Reinforcement Learning

从占用空间视角分析IRL奖励更新，证明沿e-测地线的几何影响对偶梯度，提出以平均Fisher信息预条件得到凸插值式自然梯度更新，并给出近似熵镜像下降与收敛性分析。

[阅读原文](https://arxiv.org/abs/2610.14041)

## 内容

arXiv:2610.14041v1 Announce Type: cross
Abstract: Inverse Reinforcement Learning (IRL) is classically solved using Lagrangian optimisation, by jointly optimising a primal-dual problem with gradient descent to obtain the optimal reward function parameters and corresponding optimal policy. While this algorithmic view of IRL has been highly influential, gradient-based reward updates only paint a partial picture, largely ignoring the geometry of the problem in occupancy space. In this paper, we present an occupancy-space view of reward updates in IRL. We leverage the insight that both the optimal solution and its geometry in occupancy space are known, and show that the geometry along the e-geodesic (straight line in occupancy space) toward the optimal occupancy directly affects the gradient of the IRL dual problem in reward parameter space. This perspective naturally suggests preconditioning the dual gradient with the average Fisher information along the occupancy trajectory. We show that this preconditioned gradient is just a convex interpolation of the old reward and a new target reward, yielding efficient natural-gradient-style updates with little additional computational overhead. We then analyse these occupancy-space reward updates from a Mirror Descent (MD) perspective, and show that policy search over the resulting rewards induces approximate entropic MD on the policy. Finally, we conclude with convergence results of such geometry-aware IRL algorithms.
