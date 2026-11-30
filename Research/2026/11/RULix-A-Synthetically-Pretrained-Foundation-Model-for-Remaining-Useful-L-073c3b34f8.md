---
title: "RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36076"
tags: ["RULix", "剩余寿命预测", "合成预训练"]
---

# RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction

提出RULix，仅用合成失效数据预训练xLSTM基础模型做剩余使用寿命预测。

[阅读原文](https://arxiv.org/abs/2611.36076)

## 内容

arXiv:2611.36076v1 Announce Type: cross
Abstract: Maintaining manufacturing machines is costly and hard to schedule: operators must reserve a maintenance window, procure replacement parts, and decide which machine to service first. Data-driven remaining-useful-life (RUL) estimation predicts when a machine will fail and enables planning ahead, yet it requires run-to-failure histories that production assets rarely provide. Preventive maintenance truncates degradation before failure, and industrial fleets are small, so labeled degradation data remain scarce at any single site. Recent studies therefore repurpose time-series foundation models for prognostics, while pretraining on degradation processes remains largely unexplored. This paper presents RULix, a prognostic foundation model pretrained exclusively on synthetic run-to-failure data. A synthetic prior generates sensor data from degradation processes based on stochastic differential equations (SDEs) and observed through structural causal graphs unrolled over time. An extended long short-term memory (xLSTM) encoder embeds sliding sensor windows in a latent space that represents machine dynamics, from which we predict the machine's health state, degradation dynamics, and RUL. The pretrained model is evaluated without fine-tuning on nine run-to-failure benchmarks, including the C-MAPSS turbofan benchmarks, and outperforms trained models when only two to four run-to-failure units are available. The approach is a step toward prognostic foundation models for assets with few recorded failure histories.
