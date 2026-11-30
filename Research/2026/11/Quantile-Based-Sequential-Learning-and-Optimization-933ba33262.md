---
title: "Quantile-Based Sequential Learning and Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35987"
tags: ["QSLO", "分位数", "预测优化"]
---

# Quantile-Based Sequential Learning and Optimization

论文提出分位数序列学习与优化QSLO，用单一分位水平控制可行性与事后遗憾权衡，在多维背包变体上优于ODECE且训练快1-3个数量级。

[阅读原文](https://arxiv.org/abs/2611.35987)

## 内容

arXiv:2611.35987v1 Announce Type: new
Abstract: Predict-then-optimize problems arise in resource allocation, production planning, and scheduling, where uncertain parameters must be predicted from contextual information before a decision is made. Unlike uncertainty in objective coefficients, uncertainty in the constraints can render solutions infeasible, and the cost of correcting must be accounted for. Integrated learning and optimization (ILO) methods address this by embedding the optimization problem into the training process, which requires repeated optimization and problem-specific differentiable approximations of the otherwise non-differentiable decision loss. This paper proposes a Quantile-based Sequential Learning and Optimization (QSLO) approach that predicts a conditional quantile of the uncertain parameters and uses the quantile level as a single control parameter for the feasibility vs. (post-hoc) regret trade-off, which, unlike a mean prediction, can be adjusted as correction costs change. Compared against ODECE, a state-of-the-art feasibility-aware ILO method, QSLO significantly outperforms it on two multi-dimensional knapsack variants with uncertain weights or capacities and performs comparably on a brass alloy production problem with uncertain ore quantities, while training one to almost three orders of magnitude faster when the inner optimization is expensive. These results indicate that choosing a suitable quantile and a model that fits the data is sufficient for a competitive trade-off, without the differentiable learning pipelines advocated in the ILO literature.
