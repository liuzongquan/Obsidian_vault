---
title: "EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41901"
tags: ["Agent后训练", "环境优化", "τ²-Bench"]
---

# EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training

提出EnvOpt闭环环境优化框架，在τ²-Bench、BFCL-v4与AppWorld上显著提升智能体表现。

[阅读原文](https://arxiv.org/abs/2611.41901)

## 内容

arXiv:2611.41901v2 Announce Type: replace
Abstract: Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into new training data. For tool-using agents, sustaining this process is more difficult because the data are executable environments: each round must preserve a coherent and tight connection from observed behavior to training intent, executable realization, and realized learning outcomes. Our analysis finds that even a capable agent frequently loses this connection, showing an incomplete understanding of model behavior, unfaithful implementation of intended environments, and ineffective use of feedback across iterations. To address these challenges, we introduce \method{}, a framework that organizes environment evolution around traceable training targets. It combines a traceable behavioral map to expose recurring patterns, iterative environment construction to faithfully realize training targets as executable environments, and target-conditioned context refinement to facilitate accumulated feedback utilization. This turns environment generation from a sequence of isolated attempts into a closed-loop data improvement process that adapts as the target model changes. Extensive experiments on $\tau^2$-Bench, BFCL-v4, and AppWorld show that \method{} yields substantial improvements in the target model's performance, while the vanilla agent baseline shows no consistent improvement trend.
