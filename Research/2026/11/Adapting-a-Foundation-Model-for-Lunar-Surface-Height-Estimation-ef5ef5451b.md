---
title: "Adapting a Foundation Model for Lunar Surface Height Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02448"
tags: ["DEM-DAV2", "月面高程", "LoRA微调"]
---

# Adapting a Foundation Model for Lunar Surface Height Estimation

用LoRA微调Depth Anything V2估计月面相对高程，MAE降约80%。

[阅读原文](https://arxiv.org/abs/2609.02448)

## 内容

arXiv:2609.02448v2 Announce Type: replace
Abstract: Digital elevation models (DEMs) can provide accurate height information, making it invaluable for analyzing the lunar surface. Due to recent advancements in computer vision, the focus is on generating DEMs using monocular depth estimation via deep learning. Classic lunar crater detection methods rely mainly on 2D image data. Our goal is to address this issue by developing a relative lunar surface height estimator that could provide additional information for crater localization. In this letter, we present a methodology that builds on the zero-shot relative depth estimation model Depth Anything V2 (DAV2). Other works have been using it as a state-of-the-art comparison for their proposed lunar DEM estimation method, but without adaptations to the target domain. Thus, it may underperform. Therefore, we propose a fine-tuning strategy with publicly available SPG-derived DEM data of the lunar surface, and refer to it as DEM-DAV2. Specifically, we introduce new learnable parameters in the Transformer-based encoder with low-rank adaptation (LoRA), and we unfreeze certain layers in the model's decoder. On our test set, the proposed DEM-DAV2 reduces the average MAE and RMSE by $\sim$80\% and $\sim$79\%, respectively, compared to the zero-shot DAV2. This demonstrates a significant improvement in performance compared to the zero-shot model, effectively transforming DAV2 into a reliable relative height estimator of the lunar surface. However, the predictions remain relative and require scale recovery from a low-resolution DEM such as SLDEM.
