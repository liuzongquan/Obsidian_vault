---
title: "SSMCGM-Stream: A Streaming State-Space Model for Personalized Diabetes Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28976"
tags: ["SSMCGM-Stream", "血糖预测", "状态空间模型"]
---

# SSMCGM-Stream: A Streaming State-Space Model for Personalized Diabetes Management

提出流式状态空间血糖预测模型，常数时间推理并提供可解释反事实，配套智能体给出风险感知的自然语言建议。

[阅读原文](https://arxiv.org/abs/2610.28976)

## 内容

arXiv:2610.28976v1 Announce Type: cross
Abstract: Continuous glucose monitoring supports diabetes management but requires forecasting models that are accurate, interpretable, and efficient enough for real-time deployment. We present SSMCGM-Stream, a streaming state-space model that maintains a personalized hidden state updated with each incoming glucose reading to provide constant-time forecasting, physiologically structured counterfactual reasoning, and interpretable forecasts through hidden-state attribution. Built on this foundation, SSMCGM-Agent delivers risk-aware, natural-language decision support by translating forecasts, explanations, and counterfactuals into grounded recommendations through a guarded language-model interface. Evaluated on the T1DEXI cohort, SSMCGM-Stream achieves forecasting performance comparable to strong neural baselines while substantially reducing computational cost, enabling continuous on-device diabetes decision support.
