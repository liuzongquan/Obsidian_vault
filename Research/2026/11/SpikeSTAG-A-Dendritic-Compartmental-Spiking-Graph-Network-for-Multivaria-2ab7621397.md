---
title: "SpikeSTAG: A Dendritic Compartmental Spiking Graph Network for Multivariate Time-Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.02069"
tags: ["SpikeSTAG", "脉冲神经网络", "图卷积"]
---

# SpikeSTAG: A Dendritic Compartmental Spiking Graph Network for Multivariate Time-Series Forecasting

提出SpikeSTAG脉冲图网络，用树突图模块建模变量空间依赖，理论能耗较Transformer降低约66.7%。

[阅读原文](https://arxiv.org/abs/2508.02069)

## 内容

arXiv:2508.02069v3 Announce Type: replace-cross
Abstract: Spiking Neural Networks (SNNs) offer a distinctive paradigm for temporal modeling through their intrinsic membrane potential dynamics. However, existing SNN-based forecasting methods focus exclusively on temporal processing, lacking mechanisms to capture spatial dependencies among variables. To bridge this gap, we propose SpikeSTAG, a neuromorphic spatiotemporal architecture that integrates graph-based spatial reasoning into spike-driven temporal computation. Central to our approach is the Dendritic Graph Module, which reinterprets spectral graph convolutions as biological dendritic integration --- coupling multi-scale spatial aggregation with the temporal dynamics of spiking neurons within a single computational unit. To adaptively fuse the resulting spatial and temporal representations, we further introduce a Dual-Stream Integration Module that employs competitive gating and coincidence-based amplification, selectively enhancing consistent spatiotemporal patterns while suppressing conflicting noise. Extensive experiments demonstrate that SpikeSTAG establishes a new state-of-the-art among SNN-based models and surpasses representative ANN baselines, while reducing theoretical energy consumption by approximately 66.7\% compared to Transformer architectures.
