---
title: "Enhancing Medium-range Global Weather Forecasting with Spherical Harmonic Test-Time Calibration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39581"
tags: ["SphereTTC", "天气预测", "球谐校准"]
---

# Enhancing Medium-range Global Weather Forecasting with Spherical Harmonic Test-Time Calibration

提出SphereTTC无梯度测试时校准，在截断球谐子空间用延迟真值修正冻结天气模型，11个骨干nRMSE平均降4.2%。

[阅读原文](https://arxiv.org/abs/2611.39581)

## 内容

arXiv:2611.39581v1 Announce Type: cross
Abstract: Accurate medium-range global weather forecasting is critical for disaster preparedness and resource management, yet deployed data-driven forecasters still exhibit systematic errors that vary across variables, regions, and lead times. Although the ground truth of issued forecasts becomes available continuously after deployment, existing neural calibrators either fix their parameters after offline training or rely on iterative gradient updates that trade off adaptation speed, stability, and computational cost. In this paper, we propose SphereTTC, the first gradient-free test-time calibration framework that refines the outputs of frozen global weather forecasters within a truncated spherical harmonic subspace using delayed ground truth. It couples: (1) a spherical harmonic residual correction with smooth spectral tapering, which constrains the spatial complexity of each adjustment while preserving fine-scale structure; (2) a closed-form, identity-regularized affine update estimated from a rolling history of forecast-ground-truth pairs; and (3) a chronological validation gate that sets the correction strength by evaluating corrections fitted on earlier pairs against more recent ones. Extensive experiments on ERA5 show that SphereTTC consistently reduces the overall nRMSE of all 11 forecasting backbones by 4.2% on average and outperforms existing calibration methods in error reduction.
