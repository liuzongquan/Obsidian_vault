---
title: "Shrink by the Tail, Cap by the Mean: Per-Crop Dosing for Few-Shot Denoiser Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41823"
tags: ["TailDose", "少样本去噪", "逐块剂量"]
---

# Shrink by the Tail, Cap by the Mean: Per-Crop Dosing for Few-Shot Denoiser Adaptation

提出TailDose逐块剂量控制少样本去噪器适配，使变差超过1dB的块减少13.6至24倍。

[阅读原文](https://arxiv.org/abs/2611.41823)

## 内容

arXiv:2611.41823v1 Announce Type: new
Abstract: Adapting a pretrained denoiser to a new camera from four labeled pairs raises its mean PSNR but leaves many crops worse, and no label at deployment reveals which. Common controllers scale every correction by one shared amount, leaving harmed crops unprotected. We give each crop its own dose c, the fraction of the correction it receives. A dose harms a crop exactly when a hidden quantity, the alignment of the correction with the remaining error of the pretrained output, falls below c/2. TailDose shrinks by the tail and caps by the mean: it sets c to twice a cautious low forecast of the alignment, capped at a forecast of its mean, a plug-in of the best dose under a bound on the chance of harm. Harm then needs a forecast that is too high, so for any forecast the harmed share is at most its miss rate. Two small models, trained once on development cameras, serve all cameras and adapters. Across 20 cameras, against applying the correction everywhere, TailDose makes 13.6 times fewer crops more than 1 dB worse on low-rank adapters and 24.0 times fewer on sparse adapters, with mean-gain changes of -0.05 and +0.01 dB, neither reliably different from zero.
