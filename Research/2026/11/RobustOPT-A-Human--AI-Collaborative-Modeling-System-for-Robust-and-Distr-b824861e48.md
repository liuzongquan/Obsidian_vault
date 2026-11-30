---
title: "RobustOPT: A Human--AI Collaborative Modeling System for Robust and Distributionally Robust Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36162"
tags: ["RobustOPT", "鲁棒优化", "人机协作"]
---

# RobustOPT: A Human--AI Collaborative Modeling System for Robust and Distributionally Robust Optimization

论文提出RobustOPT人机协作建模系统，让LLM直接推导鲁棒与分布鲁棒优化重构并生成求解器代码，配合可复用记忆与逐点重构校验。

[阅读原文](https://arxiv.org/abs/2611.36162)

## 内容

arXiv:2611.36162v1 Announce Type: new
Abstract: Robust optimization (RO) and distributionally robust optimization (DRO) help decision makers manage uncertainty, but their practical use requires mathematical reformulation and implementation. Recent systems use large language models (LLMs) to generate code while relying on specialized modeling software to construct these reformulations. Their workflows offer limited support for user interaction, expertise reuse, and reformulation checking. To address these limitations, we present RobustOPT, an LLM-native human--AI collaborative modeling system for RO and DRO. LLMs directly derive explicit reformulations and generate code for standard optimization solvers, without relying on specialized RO/DRO modeling software. Users participate throughout the workflow by clarifying problem assumptions before reformulation, correcting models and customizing memory during reformulation, and revising decisions after solving. A customizable memory module enables users to maintain reusable expert knowledge and independently select Math memory for reformulation and Code memory for implementation. A pointwise reformulation check compares feasibility and worst-case cost at the same decision without requiring a known optimum. Application cases illustrate how uncertainty choices affect decisions and how users reoptimize after partial implementation. Experiments show that the memory module improves evaluation pass rates, while pointwise checks reveal reformulation errors hidden by agreement with a reference optimal value.
