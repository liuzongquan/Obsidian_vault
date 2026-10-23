---
title: "Vision Transformers for Estimating Irradiance Using Data Scarce Sky Images"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30940"
tags: ["ViT", "辐照度估计", "数据稀缺"]
---

# Vision Transformers for Estimating Irradiance Using Data Scarce Sky Images

针对天空图像稀缺场景，结合大气参数与无监督云分割的双框架ViT估计散射水平辐照度，仅用单月训练即接近全量训练模型。

[阅读原文](https://arxiv.org/abs/2610.30940)

## 内容

arXiv:2610.30940v1 Announce Type: cross
Abstract: Accurate estimation of diffuse horizontal irradiance (DHI) is critical for optimising photovoltaic system performance and energy forecasting yet remains challenging in regions lacking comprehensive ground-based instrumentation. Recent advancements using Vision Transformers (ViTs) trained on extensive sky image datasets have shown promise in replacing costly irradiance measurement equipment, but the scarcity of long-term, high-quality sky imagery significantly restricts practical implementation. Addressing this critical gap, this study proposes a novel dual-framework approach designed for data-scarce scenarios. First, calculated atmospheric parameters, including extraterrestrial irradiance and cyclic time encodings, are integrated to represent sky conditions without utilising any instrumentation. Next, a sequential pipeline initially predicts synthetic global horizontal irradiance (GHI) and uses it as a feature, to refine DHI estimation. Finally, a dual-parallel architecture simultaneously processes raw and overlay-enhanced fisheye sky images. Overlays are generated through unsupervised, physics-informed cloud segmentation to highlight dynamic sky features. Empirical validation is performed using data from the Chilbolton Observatory, chosen for its temperate climate and frequent cloud variability. To simulate data-scarce conditions, models are trained on a single month (e.g., January) and evaluated across a temporally disjoint, full-year test set. Under this setup, the sequential and dual-parallel frameworks achieve RMSE values within 2-3 W/m^2 and 1-6 W/m^2, respectively, of a state-of-the-art ViT trained on the complete dataset. By combining physics-informed modelling with unsupervised segmentation, the proposed method provides a scalable and cost-effective solution for DHI estimation, advancing solar resource assessment in data-constrained environments.
