---
title: "SENSA: Visual-to-Brain Generation with Individualized Subject-State Transfer and Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28872"
tags: ["SENSA", "视-脑响应生成", "跨被试适配"]
---

# SENSA: Visual-to-Brain Generation with Individualized Subject-State Transfer and Adaptation

提出SENSA框架分离共享与图像特异神经活动并校准个体状态，仅400张配对图像实现EEG与NSD脑响应生成。

[阅读原文](https://arxiv.org/abs/2611.28872)

## 内容

arXiv:2611.28872v1 Announce Type: new
Abstract: Visual-to-brain encoding predicts neural responses to visual stimuli, supporting visual cognition research and neural decoding. However, challenges in disentangling shared from image-specific activity, together with inter-subject distribution shifts and representational heterogeneity, limit accurate encoding and cross-subject generalization with limited calibration data.
We introduce SENSA, a structured continuous neural response generation framework that separates shared activity from image-dependent responses and calibrates a compact subject state. An independent response prior captures shared activity, while complementary visual descriptors drive separable sensor-time bases and a shared Response Refiner. Subject-Adaptive Factor Transport adjusts the spatiotemporal expression of shared bases, while Source-Grounded Residual Memory predicts image-dependent corrections in source-response coordinates. Together, they personalize a frozen generator using limited paired support.
Experiments demonstrate that the generation backbone outperforms recent generators across three datasets, with image-identity perturbations confirming stimulus specificity. Using only 400 paired images, electroencephalography (EEG) and the Natural Scenes Dataset (NSD) calibration achieve residual Pearson correlations of 0.1091 and 0.2995, respectively, demonstrating effective brain-response generation and cross-subject adaptation.
