---
title: "LatentCP-DPO: Conformal Pessimism for DPO with Finite-Sample Guarantees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34275"
tags: ["LatentCP-DPO", "共形预测", "偏好优化"]
---

# LatentCP-DPO: Conformal Pessimism for DPO with Finite-Sample Guarantees

论文提出LatentCP-DPO，将共形预测不确定性集引入DPO，并给出有限样本策略次优上界。

[阅读原文](https://arxiv.org/abs/2611.34275)

## 内容

arXiv:2611.34275v1 Announce Type: cross
Abstract: Direct Preference Optimization (DPO) learns a response policy from human preference data, but with a limited dataset it can overfit to noisy or weakly informative preference labels. We introduce LatentCP-DPO, a framework that combines conformal prediction with pessimistic preference optimization for Bradley-Terry (BT) pairwise feedback and Plackett-Luce (PL) ranking feedback. Building on LatentCP's construction of uncertainty sets for unobserved model parameters, we address how to incorporate this uncertainty into preference optimization and characterize its effect on policy performance. Under exchangeability and a correctly specified preference model, we construct uncertainty sets for latent relative rewards with finite-sample marginal coverage from conformal prediction sets for observable preferences. We then learn a response policy by maximizing the worst-case expected preference log-likelihood over these uncertainty sets, using an independent collection of prompts and candidate responses without preference labels. Under suitable assumptions, we establish finite-sample upper bounds on regularized policy suboptimality that separate policy-class approximation error, conformal uncertainty, and statistical estimation error. For BT feedback, we further establish a worst-case lower bound for LatentCP-DPO that matches the upper bound's reciprocal dependence on the number of unlabeled optimization examples. The lower bound also shows that the uncertainty sets can induce a bias that persists as the optimization sample grows. Together, these results characterize both the statistical accuracy and potential limitations of preference optimization using conformal uncertainty sets. Experiments support the benefits of the proposed framework in finite preference datasets.
