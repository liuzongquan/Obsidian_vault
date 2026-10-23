---
title: "Anticipating Social Consequences with Distributional World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30657"
tags: ["DSWM", "社会世界模型", "GRPO"]
---

# Anticipating Social Consequences with Distributional World Models

提出分布社会世界模型DSWM，单次输出预测多种未来响应及其概率与结果价值。

[阅读原文](https://arxiv.org/abs/2610.30657)

## 内容

arXiv:2610.30657v1 Announce Type: new
Abstract: Social world models predict how interactions develop after an action, helping agents negotiate, cooperate and mediate. In these situations, one action can lead to several plausible futures, hence predicting only one future can overlook consequential alternatives, while exploring them through repeated simulations increases inference cost. We propose DSWM, a Distributional Social World Model that predicts alternative responses, their probabilities and immediate and final outcome values in one output per candidate action. We train a 4B model on repeated simulations using supervised fine-tuning and GRPO. At inference time, the actor uses these possible consequences to choose an action. Across three seen and two unseen environments, with interaction backbones absent from training collection, DSWM achieves the best average performance on 13 of 15 metrics. Ablations show that retaining multiple futures and their predicted probabilities improves outcomes in all five environments.
