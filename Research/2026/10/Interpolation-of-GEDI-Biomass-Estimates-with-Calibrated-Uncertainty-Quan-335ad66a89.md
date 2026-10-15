---
title: "Interpolation of GEDI Biomass Estimates with Calibrated Uncertainty Quantification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.16834"
tags: ["ANP", "GEDI生物量", "不确定性校准"]
---

# Interpolation of GEDI Biomass Estimates with Calibrated Uncertainty Quantification

论文用Attentive Neural Processes插值GEDI生物量估计，在五个生物群系中取得竞争性精度并保持不确定性校准。

[阅读原文](https://arxiv.org/abs/2601.16834)

## 内容

arXiv:2601.16834v4 Announce Type: replace-cross
Abstract: Wall-to-wall biomass density estimation from NASA's GEDI mission requires interpolating sparse LIDAR observations across heterogeneous landscapes. While Random Forest and XGBoost are widely used, they predict each location independently from satellite features, without adapting to the varying difficulty of heterogeneous landscapes. We introduce Attentive Neural Processes (ANPs), a probabilistic meta-learning architecture that explicitly conditions predictions on local observation sets as well as geospatial foundation model embeddings. ANPs learn a flexible spatial covariance approximator that is more uncertain in complex landscapes and less in homogeneous areas. We validate this approach across five distinct biomes ranging from tropical Amazonian forests to boreal, temperate, and alpine ecosystems, demonstrating that ANPs achieve competitive accuracy while maintaining uncertainty calibration. We demonstrate a scalable, empirically calibrated alternative to ensemble architectures for continental-scale biomass mapping.
