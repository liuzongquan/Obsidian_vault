---
title: "The Price of Failure Risk: Clipped Barrier Policy Gradients with Convex Regularization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2411.19193"
tags: ["风险约束", "策略梯度", "凸正则"]
---

# The Price of Failure Risk: Clipped Barrier Policy Gradients with Convex Regularization

提出带凸正则的裁剪障碍策略梯度，为资源预算失败风险提供收敛保证。

[阅读原文](https://arxiv.org/abs/2411.19193)

## 内容

arXiv:2411.19193v4 Announce Type: replace-cross
Abstract: In many control problems, actions consume a resource budget, such as a wear allowance, and the probability of exhausting it within a given horizon must stay below a tolerance. A simple, widely used approach is to augment the state with the remaining budget, subtract an interior barrier from the utility and penalize exhaustion, so that policy-gradient methods can be applied unchanged. We clip the combined one-step reward from below at a level m to keep the returns of exploratory policies finite. The clip level is a price of failure risk, since the clipped value decomposes exactly into the utility before failure, the cost of the interior margin and m times a geometric failure risk. Consequently, an approximately optimal policy maximizes utility net of margin cost among policies with no greater risk. Its risk exceeds that of any comparison policy by at most order 1/m and can be certified from its value or from validation data. Our main result proves exponential convergence of the population policy-gradient flow for every parameter regularizer that is convex along generalized geodesics and sufficiently strong relative to the price. This extends the mean-field analysis from relative entropy to weight decay and to finite networks. Relative entropy adds parameter noise and a pull toward a prior, whereas weight decay provides only the pull. Action regularization bounds changes in failure risk by the relative entropy to a reference policy. The bounds are evaluated on an exact maintenance benchmark, a fuel-tank controller, a solvable flow and a benchmark-suite task.
