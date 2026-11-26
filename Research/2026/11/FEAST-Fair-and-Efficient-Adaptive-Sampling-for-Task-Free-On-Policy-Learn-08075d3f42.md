---
title: "FEAST: Fair and Efficient Adaptive Sampling for Task-Free On-Policy Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33827"
tags: ["FEAST", "自适应采样", "语言智能体"]
---

# FEAST: Fair and Efficient Adaptive Sampling for Task-Free On-Policy Learning

提出FEAST无任务自适应采样，分离机会分配与计算分配，在GURU-18K和SMC同rollout预算下提升平均表现并保护弱能力。

[阅读原文](https://arxiv.org/abs/2611.33827)

## 内容

arXiv:2611.33827v1 Announce Type: cross
Abstract: Language agents trained from self-generated experience must allocate a limited rollout budget across heterogeneous capabilities. A common strategy is to prioritize capabilities with strong current learning signals, but in on-policy learning these signals are endogenous: past allocation changes the policy and therefore the evidence available for future allocation. This can create a feedback loop in which under-trained capabilities receive increasingly fewer opportunities to improve. We formalize this effect through the Quota-Efficiency Law (QEL), which shows that allocation history can change learning efficiency even under matched capability-specific exposure. Motivated by this, we introduce FEAST, a task-free adaptive sampling framework that separates opportunity allocation from compute allocation. FEAST dynamically discovers capability clusters while preserving their learning histories, maintains continued sampling opportunities across clusters, and reserves a rollout budget for each selected cluster. Within each budget, it progressively concentrates computation on prompts with informative reward variation. Across GURU-18K and SMC, FEAST improves average performance over competitive adaptive sampling baselines under matched rollout budgets, while better preserving learning progress on weaker capabilities. Ablation studies further support the complementary roles of cross-cluster opportunity protection and within-cluster selective allocation. Code will be released upon acceptance.
