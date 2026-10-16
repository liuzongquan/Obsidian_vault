---
title: "DiffPTS: Rethinking Diffusion ELBO for Probabilistic Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.32363"
tags: ["DiffPTS", "扩散ELBO", "概率预测"]
---

# DiffPTS: Rethinking Diffusion ELBO for Probabilistic Time Series Forecasting

在位置-尺度噪声模型下重推扩散ELBO，提出端到端优化框架DiffPTS，CRPS/MSE平均降低超14.53%/16.55%。

[阅读原文](https://arxiv.org/abs/2609.32363)

## 内容

arXiv:2609.32363v2 Announce Type: replace-cross
Abstract: Probabilistic time series forecasting requires modeling and predicting complex and time-varying distributions. Recently, Denoising Diffusion Probabilistic Model (DDPM)-based approaches have shown promise by equipping the dif- fusion process with pretrained mean and variance estimators to accommodate distributional shift. However, these methods typically follow the standard DDPM framework and consider only partial components of the evidence lower bound (ELBO), treating the training of estimators as designed regression tasks separate from the variational inference framework. To address this, we rethink the ELBO under the Location-Scale Noise Model (LSNM) and find that it naturally induces a Gaussian negative log likelihood objective for the estimators and inherently defines a joint training objective that unifies recent diffusion paradigms for probabilistic forecasting. Building on this principled ELBO reformulation, we propose Diff- PTS, a general framework that enables end-to-end optimization of all components within the ELBO. Across multiple benchmarks, DiffPTS consistently outperforms recent models, achieving state-of-the-art performance with an average CRPS/MSE reduction of over 14.53%/16.55% compared to existing diffusion-based methods. The code is available at https://github.com/wwy155/DiffPTS.
