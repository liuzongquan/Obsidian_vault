---
title: "SYN-DIGITS: A Synthetic Control Framework for Calibrated Digital Twin Simulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07513"
tags: ["SYN-DIGITS", "数字孪生", "事后校准"]
---

# SYN-DIGITS: A Synthetic Control Framework for Calibrated Digital Twin Simulation

提出模型无关的事后校准框架，数字孪生个体级相关性提升11%-417%，分布差异降低46%-57%。

[阅读原文](https://arxiv.org/abs/2604.07513)

## 内容

arXiv:2604.07513v2 Announce Type: replace-cross
Abstract: Persona simulation based on large language models---often referred to as digital twin simulation---is increasingly used for market research, recommender systems, and social science research. However, these simulations often exhibit systematic bias and miscalibration relative to real human behavior. We propose SYN-DIGITS, a model-agnostic, post-hoc calibration framework that learns relationships among questions from digital twins and transfers them to predict human responses. We focus on a cold-start setting in which no human response to the target question is observed, so calibration must rely on digital twins and human data on reference questions. Our analysis shows that, though digital twins may not reproduce individual human responses accurately, they can capture nontrivial relationships among questions that can be effectively transferred to the human side. When individual-level data is unavailable and we only have access to marginal information on reference questions, our framework also supports distribution-level calibration for predicting the distribution of human responses on the target question. Across three datasets and thirteen persona constructions, experiments show that SYN-DIGITS achieves 11% to 417% relative improvements in individual-level correlation and 46%--57% relative reductions in distributional discrepancy compared to uncalibrated baselines.
