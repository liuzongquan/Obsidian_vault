---
title: "TempoPFN: Synthetic Pre-training of Linear RNNs for Zero-shot Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.25502"
tags: ["TempoPFN", "线性RNN", "零样本预测"]
---

# TempoPFN: Synthetic Pre-training of Linear RNNs for Zero-shot Time Series Forecasting

提出仅用合成数据预训练的线性RNN时序基础模型TempoPFN，在三个零样本基准上具竞争力并开源数据与训练流程。

[阅读原文](https://arxiv.org/abs/2510.25502)

## 内容

arXiv:2510.25502v5 Announce Type: replace-cross
Abstract: Foundation models for zero-shot time series forecasting face challenges in efficient long-horizon prediction and reproducibility, with existing synthetic-only approaches underperforming on challenging benchmarks. This paper presents TempoPFN, a univariate time series foundation model based on linear Recurrent Neural Networks (RNNs) pre-trained exclusively on synthetic data. The model uses a GatedDeltaProduct architecture with state-weaving for fully parallelizable training across sequence lengths, eliminating the need for windowing or summarization techniques while maintaining robust temporal state-tracking. Our comprehensive synthetic data pipeline unifies diverse generators, including stochastic differential equations, Gaussian processes, and audio synthesis, with novel augmentations. In zero-shot evaluations on the Gift-Eval, fev-bench and Chronos-ZS benchmarks, TempoPFN achieves top-tier competitive performance, surpassing the majority of models trained on real-world data, while leveraging fully parallelizable training and inference. We open-source our complete data generation pipeline and training code, providing a reproducible foundation for future research.
