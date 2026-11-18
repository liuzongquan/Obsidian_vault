---
title: "Multimodal Masked Diffusion Autoencoder for Modeling Impaired Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23211"
tags: ["ID-MAE", "分心驾驶", "DIVERT"]
---

# Multimodal Masked Diffusion Autoencoder for Modeling Impaired Driving

论文提出ID-MAE多模态掩码扩散自编码器，并发布103小时驾驶模拟数据集DIVERT，分心检测配对AUC达0.706。

[阅读原文](https://arxiv.org/abs/2611.23211)

## 内容

arXiv:2611.23211v1 Announce Type: new
Abstract: Human cognitive state (e.g., distraction, stress), gaze, and behavior interact with the driving environment in subtle ways that AI could use to assist drivers, but ground-truth labels for human cognitive state levels are costly to obtain at scale. We propose a multimodal masked-diffusion autoencoder, ID-MAE, that adds a self-supervised objective to impairment prediction: alongside predicting the impairment label as a masked token, it reconstructs masked gaze and trajectory. To probe the effects of different modalities and types of impairments on model inference, we introduce DIVERT, a driving-simulator dataset containing 103 hours of driving data (n = 109) with ten impairment inductions spanning cognitive, visual, and emotional states, recorded with gaze, vehicle state, and scene video. We demonstrate how ID-MAE affords significant improvements in impairment inference results on both the DIVERT dataset and existing datasets, and enables strong results in additional tasks, such as trajectory and gaze prediction. For location-matched pairs, our model achieves a paired AUC of 0.706 for impairment detection on DIVERT, compared to 0.590 without reconstruction loss, improving over existing baselines. We probe the design space in terms of input modalities, masking scheme, positional encoding, attention mechanism, and decoding. We also investigate the interaction between various impairments in training and inference, demonstrating that visually demanding distractions are separable from cognitive distractions. Code and data will be available upon acceptance.
