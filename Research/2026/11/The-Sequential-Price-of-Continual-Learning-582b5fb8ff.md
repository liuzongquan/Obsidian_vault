---
title: "The Sequential Price of Continual Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.29674"
tags: ["持续学习", "顺序代价", "EWC分析"]
---

# The Sequential Price of Continual Learning

在过参数线性回归下证明顺序精确拟合稳态损失可达联合训练最优两倍，并刻画EWC代价。

[阅读原文](https://arxiv.org/abs/2609.29674)

## 内容

arXiv:2609.29674v3 Announce Type: replace-cross
Abstract: Sequential task updates are fundamental to continual learning, but their recency bias can impose a lasting performance cost. We study this cost in an overparameterized linear-regression model with i.i.d. task sampling. We prove that distribution-level forgetting and population loss converge to the same stationary limit. We quantify the additional loss incurred by sequential exact fitting, or the sequential price. If all nonzero eigenvalues of all task curvature matrices equal the same constant, the stationary loss is exactly twice the joint-training optimum. We further analyze fixed-strength elastic weight consolidation (EWC) under general task curvatures and characterize its stationary sequential price at every regularization strength. Under strong regularization, the price decays inversely with EWC strength while the number of tasks sufficient to reduce the mean-square effect of initialization by a fixed factor grows proportionally. Real Jester user ratings, with a natural encoding and training procedure, satisfy our theoretical assumptions.
