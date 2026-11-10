---
title: "Shaping Useful Noise: Energy Distributions Predict Visual Pretraining Quality"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11962"
tags: ["ELD", "合成数据筛选", "视觉预训练"]
---

# Shaping Useful Noise: Energy Distributions Predict Visual Pretraining Quality

提出能量等级分布距离ELD，用于筛选合成视觉数据并预测预训练效果。

[阅读原文](https://arxiv.org/abs/2611.11962)

## 内容

arXiv:2611.11962v1 Announce Type: cross
Abstract: Synthetic data can scale visual pretraining, but current selection criteria only partially explain which datasets train strong representations. We propose using the energy profile of a dataset--the distribution of log-probability levels it occupies under a normalised real-image density model--as an audit and curation principle for synthetic data. To operationalise this view, we introduce Energy-Level Distribution Distance (ELD), which compares real and synthetic energy distributions. Real images span sparse high-likelihood scenes and dense low-likelihood textures, so useful synthetic data should cover this energy range rather than collapse to likely but low-variation samples. Across diverse synthetic datasets, ELD exposes mismatches missed by FID and predicts pretraining performance beyond FID, LPIPS variation, and feature-space recall, including across CNN and ViT self-supervised settings. We then use ELD to resample and mix synthetic sources, matching the real-image energy histogram while preserving diversity and improving downstream transfer.
