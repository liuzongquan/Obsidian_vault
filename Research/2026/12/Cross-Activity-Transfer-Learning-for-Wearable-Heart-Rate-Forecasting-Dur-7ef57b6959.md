---
title: "Cross-Activity Transfer Learning for Wearable Heart Rate Forecasting During Loaded Marching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02827"
tags: ["心率预测", "迁移学习", "负重行军"]
---

# Cross-Activity Transfer Learning for Wearable Heart Rate Forecasting During Loaded Marching

以体育锻炼数据预训练迁移到负重行军心率预测，微调后30秒与60秒MAE下降。

[阅读原文](https://arxiv.org/abs/2612.02827)

## 内容

arXiv:2612.02827v1 Announce Type: cross
Abstract: Heart rate (HR) forecasting during loaded ruck marching can support anticipatory physiological monitoring. However, large-scale ruck march data collection is logistically challenging, limiting robust model development. This study investigates whether physical exercise data can serve as a transferable source domain for ruck march HR forecasting. We formulate wearable-based HR forecasting as a multivariate, multi-horizon time-series prediction problem and evaluate in-domain training, zero-shot transfer, and transfer with ruck march fine-tuning across 10-, 30-, and 60-second horizons. To distinguish cross-condition transfer from unseen-subject generalization, we also evaluate a strict subject-independent setting in which each held-out ruck-march medic is excluded from source-domain pretraining, with an additional 90-second analysis to characterize longer-horizon transfer. Under this protocol, fine-tuning reduced mean absolute error (MAE) for the long short-term memory (LSTM) model from 3.234 to 2.970 bpm at 30 seconds and from 5.700 to 5.060 bpm at 60 seconds. Extending the analysis to 90 seconds, MAE decreased from 7.736 to 6.522 bpm. Exact endpoint analysis showed the same longer-horizon pattern, with fine-tuning improving seven of eight held-out medics at 30, 60, and 90 seconds. These findings indicate that physical-exercise pretraining provides transferable information for ruck-march HR forecasting, while target-domain adaptation becomes increasingly valuable as prediction lead time increases.
