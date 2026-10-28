---
title: "From Deterministic to Generative Deep Learning for Urban Air Quality Reconstruction from Sparse Observations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.25687"
tags: ["空气质量重建", "扩散模型", "稀疏观测"]
---

# From Deterministic to Generative Deep Learning for Urban Air Quality Reconstruction from Sparse Observations

用确定性与扩散生成模型从稀疏站点重建四类污染物浓度，并提出免重训的真实数据迁移方法。

[阅读原文](https://arxiv.org/abs/2607.25687)

## 内容

arXiv:2607.25687v2 Announce Type: replace-cross
Abstract: Full-field reconstruction of air pollution is essential for evaluating pollution exposure and supporting public health decision-making. However, the complex interactions among pollutants, hard-to-predict weather patterns, and limited monitoring station coverage make this a complex task. We apply deep learning techniques to provide fast and accurate reconstructions from sparse observations of four key pollutants: NO2, O3, PM2.5 and PM10. Models are trained on full-field simulation data and evaluated on real-world observations collected from 9 to 28 monitoring stations in the city of Paris. We introduce a diffusion-based generative framework for multi-pollutant reconstruction and benchmark its performance against deterministic deep learning models. Despite noisy observations and strong spatial variability, the models achieve high structural similarity on simulated validation data and produce realistic spatial patterns on real-world observations, as indicated by power-spectrum analysis. We introduce data augmentation methods that enable transfer to real-world observations without retraining, allowing the models to generalise beyond the training period. These findings highlight the potential of ML models for reliable real-world deployment in air pollution reconstruction tasks.
