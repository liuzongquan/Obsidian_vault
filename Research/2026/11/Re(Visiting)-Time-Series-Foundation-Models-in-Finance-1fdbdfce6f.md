---
title: "Re(Visiting) Time Series Foundation Models in Finance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.18578"
tags: ["时序基础模型", "金融预测", "零样本"]
---

# Re(Visiting) Time Series Foundation Models in Finance

系统评测时序基础模型在金融市场的表现，发现通用预训练模型效果差，金融原生预训练才有增益。

[阅读原文](https://arxiv.org/abs/2511.18578)

## 内容

arXiv:2511.18578v2 Announce Type: replace-cross
Abstract: Financial time series forecasting is vital for trading, portfolio optimization, and risk management but is challenged by noisy, nonstationary, and heterogeneous data. Time series foundation models (TSFMs), inspired by large language models, aim to learn transferable temporal representations. Whether pre-training on massive, diverse datasets enables similar generalization to finance remains an open question. This study provides a comprehensive empirical evaluation of TSFMs in global financial markets using large-scale daily excess-return data. We assess zero-shot inference, fine-tuning, and pre-training from scratch against strong benchmarks. Off-the-shelf TSFMs generally perform poorly, while finance-native pre-training improves long-window gross portfolio performance. Larger pre-training datasets and synthetic augmentation improve selected specifications, particularly at longer input windows. Configuration changes have mixed effects across forecasting and portfolio metrics, and TSFMs do not consistently outperform strong benchmarks. These findings caution against uncritical AI adoption in finance, where insufficient validation can lead to unreliable forecasts and substantial financial losses.
