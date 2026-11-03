---
title: "Investigating the effects of the patch size in Time Series Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02750"
tags: ["patch size", "时间序列基础模型", "GIFT-Eval"]
---

# Investigating the effects of the patch size in Time Series Foundation Models

在97个GIFT-Eval任务上对比发现编码器偏好小patch、解码器呈U型并随预测跨度变化。

[阅读原文](https://arxiv.org/abs/2611.02750)

## 内容

arXiv:2611.02750v1 Announce Type: cross
Abstract: Patch size is a central design choice in patch-based time-series foundation models, controlling temporal resolution, sequence length, and computational cost. We study how this choice interacts with transformer architecture through a controlled comparison of encoder-only and decoder-only forecasting models trained with the same data mixture and optimization budget. Across 97 GIFT-Eval tasks, encoder-only models consistently benefit from smaller patches, whereas decoder-only performance follows a U-shaped trend, with an intermediate patch size performing best in aggregate. Dataset-level results further show that the preferred decoder patch size increases with the forecasting horizon. For encoder-only models, increasing context length improves performance across patch sizes, although the gains diminish beyond a context length of 2048. Finally, training-compute and CPU-latency Pareto analyses reveal complementary regimes: decoder-only models provide efficient low-cost alternatives, while encoder-only models attain the highest overall accuracy. These results show that the choice of patch size and architecture should be made depending on the forecasting horizon and deployment constraints.
