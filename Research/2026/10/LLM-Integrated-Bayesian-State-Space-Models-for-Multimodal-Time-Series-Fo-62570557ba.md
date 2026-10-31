---
title: "LLM-Integrated Bayesian State Space Models for Multimodal Time-Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.20952"
tags: ["LBS", "贝叶斯状态空间", "多模态预测"]
---

# LLM-Integrated Bayesian State Space Models for Multimodal Time-Series Forecasting

提出LLM与贝叶斯状态空间模型结合的LBS框架，在TextTimeCorpus上较SOTA提升13.20%。

[阅读原文](https://arxiv.org/abs/2510.20952)

## 内容

arXiv:2510.20952v1 Announce Type: cross
Abstract: Forecasting in the real world requires integrating structured time-series data with unstructured textual information, but existing methods are architecturally limited by fixed input/output horizons and are unable to model or quantify uncertainty. We address this challenge by introducing LLM-integrated Bayesian State space models (LBS), a novel probabilistic framework for multimodal temporal forecasting. At a high level, LBS consists of two components: (1) a state space model (SSM) backbone that captures the temporal dynamics of latent states from which both numerical and textual observations are generated and (2) a pretrained large language model (LLM) that is adapted to encode textual inputs for posterior state estimation and decode textual forecasts consistent with the latent trajectory. This design enables flexible lookback and forecast windows, principled uncertainty quantification, and improved temporal generalization thanks to the well-suited inductive bias of SSMs toward modeling dynamical systems. Experiments on the TextTimeCorpus benchmark demonstrate that LBS improves the previous state-of-the-art by 13.20% while providing human-readable summaries of each forecast. Our work is the first to unify LLMs and SSMs for joint numerical and textual prediction, offering a novel foundation for multimodal temporal reasoning.
