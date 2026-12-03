---
title: "AOG-Net: Adaptive Ocean Graph Learning and Bidirectional Mamba Network for Sea Surface Temperature Forecasting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02988"
tags: ["海表温度", "自适应图学习", "Mamba"]
---

# AOG-Net: Adaptive Ocean Graph Learning and Bidirectional Mamba Network for Sea Surface Temperature Forecasting

AOG-Net用自适应海洋图与双向Mamba预测海表温度，渤海、东海、南海15天预报MAE最多降30.9%。

[阅读原文](https://arxiv.org/abs/2612.02988)

## 内容

arXiv:2612.02988v1 Announce Type: cross
Abstract: Sea surface temperature (SST) forecasting is essential for weather prediction, marine environmental monitoring, and coastal risk assessment. However, accurate SST prediction remains challenging because ocean temperature fields exhibit complex spatial correlations shaped by regional geography, ocean currents, and atmospheric conditions, as well as long-range temporal dependencies. To address these challenges, we propose an Adaptive Ocean Graph Learning and Bidirectional Mamba Network (AOG-Net) for regional SST prediction. Given historical SST observations, AOG-Net first learns an initial graph over valid ocean grids using Gaussian-kernel similarity, and then adaptively refines the graph structure through a graph spiking attention mechanism. The learned graph is used by graph convolutional layers to extract spatial representations, while a bidirectional Mamba module models temporal dependencies within the historical sequence. Finally, a decoder predicts future SST fields over the target time window. Experiments on NOAA OI-SST data from three marine areas of China, including the Bohai Sea, the East China Sea (ECS), and the South China Sea (SCS), show that AOG-Net consistently outperforms representative temporal, spatial, and spatiotemporal baselines across multiple forecasting horizons. In particular, for 15-day prediction, AOG-Net reduces MAE by up to 30.90%, 19.38%, and 12.44% on Bohai Sea, ECS, and SCS datasets, respectively. Source code is publicly accessed at https://github.com/DEI-OUC/AOG-Net
