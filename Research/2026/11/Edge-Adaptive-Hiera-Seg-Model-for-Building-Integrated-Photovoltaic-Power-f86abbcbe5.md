---
title: "Edge-Adaptive Hiera-Seg Model for Building-Integrated Photovoltaic Power Forecasting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21680"
tags: ["BIPV", "光伏预测", "边缘设备"]
---

# Edge-Adaptive Hiera-Seg Model for Building-Integrated Photovoltaic Power Forecasting

提出边缘自适应HieraSeg模型，融合多朝向视觉与辐照信息做建筑光伏短期功率预测。

[阅读原文](https://arxiv.org/abs/2611.21680)

## 内容

arXiv:2611.21680v1 Announce Type: new
Abstract: Building integrated photovoltaic power forecasting is challenging because facade orientation, rooftop geometry, nearby buildings, vegetation, cloud movement, module temperature, inverter status and edge device reliability jointly affect power generation. This paper proposes an edge-adaptive HieraSeg model for short term BIPV power forecasting with multi-orientation visual-irradiance fusion. RGB facade images, optional thermal cues, irradiance measurements, module temperature, facade orientation, rooftop masks, shading labels, sky condition, historical power and edge device state are aligned into synchronous forecasting windows. HieraSeg extracts hierarchical regions from facade, rooftop, sky, shadow and background images, while the edge-adaptive module changes feature weights under missing frames, latency shifts and local shading changes. The segmentation branch identifies occluded module areas and separates facade, rooftop, sky and background evidence before the forecasting head estimates future BIPV output. Experiments are designed on a simulated multibuilding BIPV dataset with unseen building and unseen orientation tests. The model reports predicted power, confidence interval, dominant evidence, occlusion contribution, orientation contribution and energy-management review priority. This output is intended to show whether the forecast is driven by irradiance change, visible shading, orientation response, stale edge information or recent power history. The framework supports local forecasting at edge controllers with limited communication delay and computing resources, linking visual occlusion, irradiance dynamics and power history to traceable forecasting results for building energy management, microgrid scheduling and BIPV operation planning.
