---
title: "Awareness-Enabled Physics for Missing-Mechanism Discovery in Battery Ageing Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00004"
tags: ["A2PN", "电池老化", "缺失机制发现"]
---

# Awareness-Enabled Physics for Missing-Mechanism Discovery in Battery Ageing Dynamics

提出A2PN，用Awareness感知模型失配并自主发现电池老化缺失机制，47块电池SoH预测误差0.016。

[阅读原文](https://arxiv.org/abs/2612.00004)

## 内容

arXiv:2612.00004v1 Announce Type: new
Abstract: Accurate prediction of battery ageing is limited not only by parameter uncertainty, but also by physical mechanisms that are absent from the governing model and progressively emerge during long-term operation. Existing physics-informed learning approaches generally operate within prescribed physical structures and therefore have limited capability to determine when and how those structures should evolve. Here we introduce an Awareness-enabled Associative Physics Network (A2PN), in which model mismatch generates node-wise Awareness across the electrochemical domain. The adaptive dynamics of Awareness provide the fundamental state through which the model senses structural insufficiency and initiates autonomous physical adaptation. On a slower cycle-level timescale, Awareness-induced physical evidence drives autonomous competition among candidate mechanisms and enables cognition of the dominant ageing process, while information accumulated from multiple batteries is progressively consolidated into transferable cross-battery memory. Without prescribing the evolution of the missing degradation source a priori, the resulting electrochemical model generalizes across batteries with terminal SoH spanning approximately 0.8 to 0.2. Using only the first 100 cycles for initialization, the A2PN reproduces the subsequent SoH trajectories of 47 validation batteries with a mean prediction error of 0.016. Finally, deployment on a resource-constrained edge platform demonstrates the feasibility of online operation. These results establish a pathway towards physical models that can sense their own insufficiency, autonomously identify missing ageing mechanisms and progressively evolve their governing representation during operation.
