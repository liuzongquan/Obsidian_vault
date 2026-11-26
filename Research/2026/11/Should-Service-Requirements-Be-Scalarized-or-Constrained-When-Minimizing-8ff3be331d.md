---
title: "Should Service Requirements Be Scalarized or Constrained When Minimizing Costs? A Case Study on HVAC Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33946"
tags: ["HVAC控制", "约束优化", "服务要求"]
---

# Should Service Requirements Be Scalarized or Constrained When Minimizing Costs? A Case Study on HVAC Control

在Smart Buildings Challenge上比较服务要求的标量化与约束化处理，发现软约束权重需超过影子价格，训练集调优权重在未见建筑上差3.9%。

[阅读原文](https://arxiv.org/abs/2611.33946)

## 内容

arXiv:2611.33946v1 Announce Type: new
Abstract: Automated decision systems, from learned policies to model-based optimizers, often minimize costs such as energy or resource use while meeting a service requirement, for example the quality of service (QoS) specified in a service level agreement (SLA), a comfort band, or a safety margin. The requirement can be scalarized with the costs into a single objective, with a fixed or an adaptively tuned (Lagrangian) weight, or it can be imposed as a constraint. We study this choice in the Smart Buildings Challenge, in which a single policy controls the heating, ventilation and air conditioning (HVAC) of previously unseen buildings and is evaluated by a weighted sum of comfort, energy cost and carbon emissions. With all other components fixed, we compare the two treatments in model-based optimization, represented by model predictive control (MPC) with the requirement as a hard or a soft (l1-penalized) constraint, and in learned policies, represented by proximal policy optimization (PPO) with a fixed or a Lagrangian penalty in the reward or a projection layer on the action. In MPC, the soft constraint reproduces the hard one once its weight exceeds the requirement's shadow price, which the challenge's comfort weight exceeds approximately fourfold; below this weight, comfort is sacrificed, and under a metric that values comfort below its shadow price the soft constraint outperforms the hard one by up to 28%. A weight tuned on the training buildings is 3.9% worse than the hard constraint on 48 unseen buildings, because the shadow price varies across buildings. In PPO, the projected policy satisfies the requirement from the outset and leads early in training; with longer training, the Lagrangian policy overtakes it while the projected policy deteriorates, and the fixed penalty does not learn to satisfy the requirement.
