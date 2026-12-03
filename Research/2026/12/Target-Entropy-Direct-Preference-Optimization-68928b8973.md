---
title: "Target-Entropy Direct Preference Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03195"
tags: ["DPO", "熵正则", "偏好优化"]
---

# Target-Entropy Direct Preference Optimization

Target-Entropy DPO把偏好回复平均token熵拉向目标值，在Mistral-7B与Llama-3-8B上优于DPO。

[阅读原文](https://arxiv.org/abs/2612.03195)

## 内容

arXiv:2612.03195v1 Announce Type: new
Abstract: Direct preference optimization (DPO) has become a widely used approach for aligning language models with pairwise preferences. However, its relative ranking objective does not explicitly control the predictive confidence of the policy on preferred responses, allowing preference optimization to produce overly sharp token distributions. Although entropy maximization can alleviate overconfidence, unconstrained entropy promotion may introduce excessive uncertainty. We propose Target-Entropy DPO, a simple extension that steers the average token-level predictive entropy of preferred responses toward a prescribed target. The resulting two-sided regularization preserves the original DPO objective while discouraging both entropy contraction and uncontrolled entropy growth. Target-Entropy DPO requires no additional reward model or data annotation and introduces minimal implementation overhead. Across full-parameter preference-tuning experiments with multiple random seeds and judge models, our method consistently improves alignment performance, outperforming DPO and several recently proposed variants on both Mistral-7B and Llama-3-8B. Further analysis demonstrates that moderate target entropy provides a better quality-confidence trade-off than one-sided entropy regularization. All code and materials will be open-sourced.
