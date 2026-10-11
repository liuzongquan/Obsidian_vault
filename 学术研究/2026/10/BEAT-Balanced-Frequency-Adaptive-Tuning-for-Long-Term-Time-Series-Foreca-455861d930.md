---
title: "BEAT: Balanced Frequency Adaptive Tuning for Long-Term Time-Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2501.19065"
tags: ["BEAT", "时间序列预测", "频率自适应"]
---

# BEAT: Balanced Frequency Adaptive Tuning for Long-Term Time-Series Forecasting

提出BEAT框架，结合频率特定误差监测与自适应梯度调制，在七个真实数据集上取得竞争性预测表现。

[阅读原文](https://arxiv.org/abs/2501.19065)

## 内容

arXiv:2501.19065v3 Announce Type: replace-cross
Abstract: Long-term time-series forecasting supports a wide range of applications, including weather prediction and electricity demand planning. Frequency-domain methods address this task by decomposing observations into components that describe temporal variations at different scales. However, separate representations do not by themselves provide an explicit mechanism for adjusting the training emphasis across components. Under a shared forecasting objective, the frequency-specific networks can retain different levels of coefficient prediction error, motivating an error-dependent adjustment to their gradients. To this end, we propose BEAT (Balanced frEquency Adaptive Tuning), a framework that combines frequency-specific error monitoring with adaptive gradient modulation. We design a Frequency-Specific Monitor that compares predicted and target wavelet coefficients in a common normalized space and expresses each discrepancy relative to a reference error computed from the detail components. We further introduce a Dynamical Gradient Balancer that converts these ratios into positive, bounded coefficients. Components with higher relative errors receive larger gradient weights, whereas those with lower relative errors receive smaller weights. A shared modulation-strength parameter controls the departure from unmodulated training, and the monitoring and balancing operations are used only during training. Experiments on seven real-world datasets show that BEAT achieves competitive performance against state-of-the-art forecasting methods.
