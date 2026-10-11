---
title: "Budgeted Multi-Source Counterfactual Annotation for Off-Policy Evaluation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 74
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10974"
tags: ["反事实标注", "离线策略评估", "预算分配"]
---

# Budgeted Multi-Source Counterfactual Annotation for Off-Policy Evaluation

研究上下文赌博机OPE中预算受限的多源反事实标注分配，MSE较无标注分别降低20.58%和10.77%。

[阅读原文](https://arxiv.org/abs/2610.10974)

## 内容

arXiv:2610.10974v1 Announce Type: cross
Abstract: Off-policy evaluation (OPE) estimates the value of a target policy from logged data, but limited behavior-policy coverage can force high-variance reweighting or reward-model extrapolation. Counterfactual annotations can add evidence about unobserved actions, yet practical sources, including domain experts and large language models (LLMs), may be costly, biased, or noisy. We study budgeted acquisition of such annotations for contextual-bandit OPE. Given source-specific costs and error profiles, we formulate an integer allocation problem over context-action pairs and annotation sources to minimize the component of estimator variance that depends on the annotation plan. We characterize when annotations are valuable through a first-annotation threshold and local annotation-value regimes. For the coupled multi-source problem, we develop a majorization-minimization algorithm with dynamic-programming subroutines that monotonically improves the objective. Experiments in synthetic clinical and LLM-annotated education bandits show that our allocation method reduces fixed-profile mean squared error (MSE) by 20.58% and 10.77%, respectively, relative to no annotation.
