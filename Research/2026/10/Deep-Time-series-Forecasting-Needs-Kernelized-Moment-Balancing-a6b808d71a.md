---
title: "Deep Time-series Forecasting Needs Kernelized Moment Balancing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.00717"
tags: ["KMB-DF", "时间序列预测", "核矩平衡"]
---

# Deep Time-series Forecasting Needs Kernelized Moment Balancing

提出核化矩平衡直接预测KMB-DF，从再生核希尔伯特空间自适应选择平衡函数以充分对齐预测与真值分布，跨模型提升预测精度。

[阅读原文](https://arxiv.org/abs/2602.00717)

## 内容

arXiv:2602.00717v2 Announce Type: replace-cross
Abstract: Deep time-series forecasting can be formulated as a distribution balancing problem aimed at aligning the distribution of the forecasts and ground truths. According to Imbens' criterion, balancing two distributions requires that their first moments be identical with respect to any balancing function. We demonstrate that existing objectives enforce moment matching only for one or two predefined balancing functions, thus failing to achieve full distribution balance. To address this limitation, we propose direct forecasting with kernelized moment balancing (KMB-DF). Unlike existing objectives, KMB-DF adaptively selects the most informative balancing functions from a reproducing kernel Hilbert space (RKHS) to enforce sufficient distribution balancing. A tractable and differentiable formulation is derived to enable estimation from empirical samples and seamless integration into gradient-based training pipelines. Extensive experiments across multiple models and datasets show that KMB-DF consistently improves forecasting accuracy and achieves state-of-the-art performance. Code is available at https://anonymous.4open.science/r/KMB-DF-403C.
