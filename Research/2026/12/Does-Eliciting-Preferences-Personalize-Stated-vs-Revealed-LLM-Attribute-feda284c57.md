---
title: "Does Eliciting Preferences Personalize? Stated vs Revealed LLM Attribute Priorities in Human-LLM Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01609"
tags: ["PRISM对齐", "偏好获取", "个性化校准"]
---

# Does Eliciting Preferences Personalize? Stated vs Revealed LLM Attribute Priorities in Human-LLM Interaction

基于PRISM数据发现用户声明的偏好与其评分隐含权重仅弱相关（秩相关0.22），声明偏好未能提升预测。

[阅读原文](https://arxiv.org/abs/2612.01609)

## 内容

arXiv:2612.01609v1 Announce Type: cross
Abstract: Intelligent interfaces increasingly ask users which qualities they want from a language model (factuality, safety, helpfulness, and the like) in order to personalize its behavior. But asking personalizes only if the answers predict a user better than giving everyone the same default. Using the PRISM Alignment dataset, which links 1,500 participants' stated priorities and sociodemographics to their ratings of 8,011 live conversations with 21 LLMs, we compare, for 1,330 participants, the priorities they state in a survey with those implied by how their ratings respond to the same qualities (a rating-predictive weight, not a behavioral choice). The two agree only weakly (mean within-person rank correlation 0.22): ratings reward helpfulness far above any other quality, and safety drops furthest. For this task and these models, knowing a user's stated priorities does not detectably improve predictions of how that user rates new conversations: a single ordering learned from other users does as well (with no gain from adding stated priorities), and so do population-wide coefficients when predicting scores directly. A user's own past ratings add essentially nothing either, beyond how generously that user rates overall: with a median of 6 conversations per person, these data cannot distinguish small individual attribute weighting from weighting that is merely unestimable. Demographic differences appear in how highly people state safety as a priority, with no detectable difference in how they reward it. Stated preferences may still serve as constraints a user wants respected; for prediction, however, interfaces should validate elicitation against a strong default, calibrate to each user's rating level before weighting qualities, and treat disagreement between what users say and reward as a prompt for clarification rather than a license to overwrite their choices.
