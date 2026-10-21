---
title: "TPO: Tri-level Distributionally Robust Learning for OOD Direct Preference Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28229"
tags: ["TPO", "分布鲁棒", "DPO"]
---

# TPO: Tri-level Distributionally Robust Learning for OOD Direct Preference Optimization

提出TPO三级分布鲁棒框架，用分层矩形模糊集刻画组级、提示级与偏好级偏移，基于Wasserstein距离导出含边际惩罚、对抗扰动与最差组重加权的目标。

[阅读原文](https://arxiv.org/abs/2610.28229)

## 内容

arXiv:2610.28229v1 Announce Type: cross
Abstract: Direct Preference Optimization (DPO) minimizes empirical risk over observed preference comparisons, implicitly assuming that the training preference distribution matches the deployment preference distribution. In practice, this i.i.d. assumption often fails, as preference distribution shift exhibits a natural hierarchical structure across three levels: group-level shift, prompt-level shift, and preference-level shift. Such multi-level distributional mismatch poses a critical challenge for safe LLM deployment, yet existing robust DPO methods typically either model uncertainty over the joint preference distribution or focus on individual sources of shift, leaving the hierarchical structure of OOD preference shifts underexplored. We propose TPO, a tri-level distributionally robust framework for OOD preference alignment, which jointly models all three levels of distributional uncertainty through a hierarchically structured rectangular ambiguity set. By instantiating it with Wasserstein distance, we derive a tractable and interpretable objective that combines a closed-form preference-level margin penalty, prompt-level adversarial embedding perturbation, and worst-case group reweighting, each governed by an independent radius. We establish finite-sample convergence guarantees and empirically validate the effectiveness of TPO over existing robust DPO methods.
