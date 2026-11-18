---
title: "DARWIN: a Geospatial Foundation Model for Marine Intelligence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22496"
tags: ["DARWIN", "海洋基础模型", "叶绿素a"]
---

# DARWIN: a Geospatial Foundation Model for Marine Intelligence

论文发布海洋地理空间基础模型DARWIN，仅用10%监督数据即超越随机初始化全量训练模型。

[阅读原文](https://arxiv.org/abs/2611.22496)

## 内容

arXiv:2611.22496v1 Announce Type: new
Abstract: We present DARWIN, a geospatial foundation model for marine intelligence. Recent Earth-observation foundation models have concentrated on terrestrial domains. The marine realm poses distinct challenges: missingness, multi-modal physical and biogeochemical variables, sparse labels, and dynamics that are transient, multi-scale, and non stationary over time. DARWIN adapts a masked-autoencoder backbone to these properties through missingness-aware encoding, expanded spatial and temporal masking, and Fourier-style positional embeddings, and is pretrained on 26 years of global Copernicus reanalysis together with GEBCO bathymetry.
On predicting chlorophyll-a, the pretrained backbone attains the lowest monthly relative error in every month of 2022, outperforming both no-encoder baselines and an identically architected random-init encoder. At 10% of the supervised training data, DARWIN already surpasses the random-init model trained on 100% of the data. Embedding analysis and qualitative reconstructions show that DARWIN captures coherent oceanographic structure rather than memorising input statistics, providing a scalable backbone for downstream marine applications such as anomaly detection, species distribution modelling, and environmental monitoring.
