---
title: "Risk-Aware Alignment Must Incorporate Reward Uncertainty"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2410.23726"
tags: ["奖励不确定性", "风险对齐", "策略优化"]
---

# Risk-Aware Alignment Must Incorporate Reward Uncertainty

研究含噪奖励下的策略优化风险，证明以奖励协方差加权二次范数为最优正则，并提出基于奖励方差估计的对齐算法。

[阅读原文](https://arxiv.org/abs/2410.23726)

## 内容

arXiv:2410.23726v2 Announce Type: replace
Abstract: We consider the problem of policy optimization with noisy rewards, where the policy is constrained to be in the neighborhood of a reference policy.We study the risk of the policy optimization process, defined to be the chance of obtaining a policy worse off than the reference policy. In an idealized multivariate Gaussian model for the noisy reward function, we show that the regularizer achieving optimal risk in a suitably local neighborhood of the reference policy is the quadratic norm weighted by the reward covariance matrix. This result is used to develop a new policy optimization algorithm based on regularization via reward variance estimates. Experiments across synthetic bandit models, large language models and reward models show that this algorithm yields more robust alignment outcomes than existing approaches.
