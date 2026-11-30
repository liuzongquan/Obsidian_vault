---
title: "The Price of Failure Risk: Clipped Barrier Policy Gradients with Convex Regularization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2411.19193"
tags: ["策略梯度", "风险约束", "屏障函数"]
---

# The Price of Failure Risk: Clipped Barrier Policy Gradients with Convex Regularization

研究带预算耗尽风险上限的策略学习，提出截断屏障策略梯度与凸正则化，给出超额风险界及人口梯度流指数收敛证明。

[阅读原文](https://arxiv.org/abs/2411.19193)

## 内容

arXiv:2411.19193v5 Announce Type: replace-cross
Abstract: We study policy learning when a decision maker limits the probability of exhausting a resource budget by a specified horizon. We add the remaining budget to the state, subtract an interior barrier from utility and clip the resulting reward below at $-m$. The expected discounted return equals stopped utility less the interior loss and a charge of $m/(1-\beta)$ per unit of geometric failure risk, where $\beta$ is the discount factor. An approximate maximizer is within its optimization error of the best utility net of interior loss among policies with no greater geometric risk. We bound its excess risk over a comparison policy in terms of interior loss, regularization cost and optimization error. The bound scales as $1/m$ when these terms are uniformly bounded. Risk can be assessed from a valid lower bound on value or from independent trajectories of the fixed policy. We prove exponential convergence of the exact population gradient flow when the parameter regularizer supplies sufficient curvature along generalized geodesics. The analysis covers relative entropy and convex potentials such as weight decay. For suitable potentials it also describes continuous-time training of a finite network. We bound the changes in value and risk when units are sampled independently from a softmax parameter law, and relate failure risk to the achieved action relative entropy to a reference policy. We illustrate the results with a grid-based wear-allowance benchmark, a learned lander and a numerically computed population gradient flow.
