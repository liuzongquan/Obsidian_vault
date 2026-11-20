---
title: "What a Calibrated Probability Hides: Belief-Level Post-Training for Decision Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25168"
tags: ["BGPO", "信念分组", "决策校准"]
---

# What a Calibrated Probability Hides: Belief-Level Post-Training for Decision Models

提出信念分组策略优化，用贝叶斯推断区分人群分歧与不确定性，在意见、安全与情感基准上取得最低JS散度。

[阅读原文](https://arxiv.org/abs/2611.25168)

## 内容

arXiv:2611.25168v1 Announce Type: new
Abstract: A calibrated decision model can predict how often each answer is chosen. The same prediction can reflect disagreement among people who are confident in their choices or uncertainty among people who share a belief. Disagreement calls for identifying whose perspective applies, while uncertainty calls for gathering more evidence. Standard post-training scores a single prediction against one observed choice at a time, learning the pooled distribution without distinguishing these two sources of uncertainty. We introduce Belief-Grouped Policy Optimization (BGPO). The policy proposes a list of beliefs, estimates their prevalence, and predicts a choice distribution for each. During training, BGPO uses Bayes' rule to estimate how likely each belief was to generate an observed choice. These estimates weight the choice's contribution to each belief's log-score reward. To discover rare beliefs, the policy also proposes lists after seeing a few observed choices and retains them only if they predict held-out choices well. At inference, the policy uses only the question and combines the belief-specific distributions by prevalence to produce a calibrated aggregate prediction. On benchmarks covering opinions, conversation safety, emotions elicited by artwork, and photo aesthetics, BGPO achieves the lowest conditional, worst-group, and overall Jensen-Shannon divergence across model initializations. It improves conditional divergence on both text and image tasks. On a synthetic image task with known beliefs, BGPO recovers the underlying groups more accurately than baselines trained with belief labels.
