---
title: "Off-Policy Evaluation and Learning for Survival Outcomes Under Censoring"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.22900"
tags: ["离线策略评估", "删失", "生存分析"]
---

# Off-Policy Evaluation and Learning for Survival Outcomes Under Censoring

提出IPCW-IPS与IPCW-DR估计器，处理右删失生存结果的离线策略评估与学习。

[阅读原文](https://arxiv.org/abs/2603.22900)

## 内容

arXiv:2603.22900v2 Announce Type: replace-cross
Abstract: Optimizing survival outcomes, such as patient survival or customer retention, is a critical objective in data-driven decision-making. Off-Policy Evaluation~(OPE) provides a powerful framework for assessing such decision-making policies using logged data alone, without the need for costly or risky online experiments in high-stakes applications. However, typical estimators are not designed to handle right-censored survival outcomes, as they ignore unobserved survival times beyond the censoring time, leading to systematic underestimation of the true policy performance. To address this issue, we propose a novel framework for OPE and Off-Policy Learning~(OPL) tailored for survival outcomes under censoring. Specifically, we introduce IPCW-IPS and IPCW-DR, which employ the Inverse Probability of Censoring Weighting technique to explicitly deal with censoring bias. We theoretically establish that our estimators are unbiased and that IPCW-DR achieves double robustness, ensuring consistency if either the propensity score or the outcome model is correct. Furthermore, we extend this framework to constrained OPL to optimize policy value under budget constraints. We demonstrate the effectiveness of our proposed methods through simulation studies and illustrate their practical impacts using public real-world data for both evaluation and learning tasks.
