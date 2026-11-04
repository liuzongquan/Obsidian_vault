---
title: "TPO: Tri-level Distributionally Robust Learning for OOD Direct Preference Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.28229"
tags: ["TPO", "鲁棒DPO", "分布偏移"]
---

# TPO: Tri-level Distributionally Robust Learning for OOD Direct Preference Optimization

提出三层分布鲁棒偏好优化框架，用分层矩形模糊集联合建模组、提示与偏好级分布偏移。

[阅读原文](https://arxiv.org/abs/2610.28229)

## 内容

arXiv:2610.28229v2 Announce Type: replace-cross
Abstract: Direct Preference Optimization (DPO) minimizes empirical risk over observed preference comparisons, implicitly assuming that the training preference distribution matches the deployment preference distribution. In practice, this distributional assumption often fails, as preference distribution shifts can arise at three levels: group-level shift, prompt-level shift, and preference-level shift. Such multi-level distributional mismatch poses a critical challenge for safe LLM deployment, yet existing robust DPO methods typically either model uncertainty over the joint preference distribution or focus on individual sources of shift, leaving the hierarchical structure of OOD preference shifts underexplored. We propose TPO, a tri-level distributionally robust framework for OOD preference alignment, which jointly models all three levels of distributional uncertainty through a hierarchically structured rectangular ambiguity set. By instantiating it with Wasserstein distance, we derive a tractable and interpretable objective that combines a preference-level margin penalty, prompt-level adversarial embedding perturbation, and worst-case group reweighting, each governed by an independent radius. We establish finite-sample convergence guarantees and empirically validate the effectiveness of TPO across diverse OOD environments.
