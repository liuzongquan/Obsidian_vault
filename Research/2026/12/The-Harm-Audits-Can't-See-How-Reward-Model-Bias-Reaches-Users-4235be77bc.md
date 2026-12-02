---
title: "The Harm Audits Can't See: How Reward-Model Bias Reaches Users"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02240"
tags: ["PickGap", "奖励模型偏差", "AAVE"]
---

# The Harm Audits Can't See: How Reward-Model Bias Reaches Users

提出PickGap从奖励模型实际选择答案审计群体偏差，发现AAVE使用者在15种设置中均获更差答案；SameSay在13/15设置改善。

[阅读原文](https://arxiv.org/abs/2612.02240)

## 内容

arXiv:2612.02240v1 Announce Type: new
Abstract: Reward models decide which answers language-model users receive, at deployment and through post-training. While fairness audits of reward models compare score levels across groups or accuracy on fixed, synthetically rewritten preference pairs, they do not test whether group differences change the answers each group receives. We propose PickGap, an audit protocol that moves fairness auditing from the scores a reward model assigns to the answers it picks for each group. PickGap compares best-of-N accuracy on the policy's own responses to each group's version of a question, swapping only the version the reward model reads to attribute the gap to it. We further propose SameSay, a label-free ranking distillation that trains the reward model, on a few hundred pairs, to rank responses to one group's version of a question as it ranks them for the other. In a case study of African American Vernacular English (AAVE) on three tasks and five reward models, PickGap shows AAVE speakers receiving worse answers in all 15 settings, including 12 where score audits judge the reward model favorable to AAVE. Across eight reward models, a published dialect audit is uncorrelated with this harm. SameSay improves these answers in 13 of 15 settings, whereas counterfactual data augmentation raises the audit metric without improving them.
