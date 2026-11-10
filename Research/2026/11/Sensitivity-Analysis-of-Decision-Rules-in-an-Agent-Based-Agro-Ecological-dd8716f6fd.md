---
title: "Sensitivity Analysis of Decision Rules in an Agent-Based Agro-Ecological Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.22420"
tags: ["HSIC-ANOVA", "敏感性分析", "农业生态"]
---

# Sensitivity Analysis of Decision Rules in an Agent-Based Agro-Ecological Model

将作物管理决策编码为分层设计空间，用随机森林监督的HSIC-ANOVA分析分支参数敏感性。

[阅读原文](https://arxiv.org/abs/2610.22420)

## 内容

arXiv:2610.22420v2 Announce Type: replace
Abstract: Agent-based models are well-suited for modelling agro-ecological systems for decision-making, yet turning their simulations into actionable insight requires identifying which decisions actually drive the behaviours. In such a context, sensitivity analysis stumbles upon a structural feature of many complex systems: the parameters are not a flat vector but a decision tree in which many parameters appear only when a higher-level choice activates them. Classical global sensitivity analysis presupposes independent inputs over a fixed Cartesian product and is ill-posed on such a branched space and biased by construction. We instead treat the structure of the decisions as a first-class modelling object. Using advanced surrogate modelling techniques, we encode the crop-management itinerary of the high-resolution agro-ecological modelling platform MAELIA as a hierarchical design space featuring both categorical and numerical variables. We propose a novel dedicated method to analyse this kind of hierarchical space, a random-forest-supervised HSIC-ANOVA, which ranks main effects and interactions natively on the tree while placing rarely and always active decisions on an equal footing. We show how, when applied to simulation outputs such as nitrogen leaching, soil organic carbon variation, and yield predictions, it can deliver an interpretable, decision-oriented reading.
