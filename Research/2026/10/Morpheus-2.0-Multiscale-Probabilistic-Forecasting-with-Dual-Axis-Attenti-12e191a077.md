---
title: "Morpheus-2.0: Multiscale Probabilistic Forecasting with Dual-Axis Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24321"
tags: ["Morpheus-2.0", "双轴注意力", "GIFT-Eval"]
---

# Morpheus-2.0: Multiscale Probabilistic Forecasting with Dual-Axis Attention

提出Morpheus-2.0时间序列基础模型，双轴注意力与可变预测长度，在GIFT-Eval取得0.646相对MASE与最低相对CRPS。

[阅读原文](https://arxiv.org/abs/2610.24321)

## 内容

arXiv:2610.24321v1 Announce Type: cross
Abstract: A universal forecaster is trained once and applied everywhere, so it must serve tasks whose schemas, forecast horizons, and temporal resolutions all differ. The number of targets and covariates changes from dataset to dataset, horizons vary by orders of magnitude, and sampling rates range from seconds to years. Existing time-series foundation models address these only in part, since they isolate each series or visit the two grid relations in separate blocks, and they fix the horizon and resolution before training begins. We introduce Morpheus-2.0, a compact encoder-only foundation model that represents targets and covariates on a single variable-time grid. Its dual-axis attention runs both relations side by side in every layer, one across variables at a timestep and one across time within a variable; a learned gate weights the two per layer, and an axis-aware rotary encoding preserves both grid coordinates. The forecast length is sampled during training, so one set of weights spans short to long horizons at no additional inference cost. Morpheus-2.0 Multiscale extends the model to several temporal resolutions at once, weighting them according to the series being forecast. Across GIFT-Eval, which spans several domains and frequencies, the two models give complementary operating points: Morpheus-2.0 attains 0.685 relative MASE with 81M parameters, while the larger Morpheus-2.0 Multiscale attains 0.646 relative MASE and 0.455 relative CRPS, the lowest of any published system on both metrics.
