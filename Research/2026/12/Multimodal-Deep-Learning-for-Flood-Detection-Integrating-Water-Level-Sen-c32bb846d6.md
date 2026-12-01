---
title: "Multimodal Deep Learning for Flood Detection: Integrating Water Level Sensors, Rainfall, Cameras, and Satellite Imagery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38037"
tags: ["洪水检测", "多模态融合", "水位预测"]
---

# Multimodal Deep Learning for Flood Detection: Integrating Water Level Sensors, Rainfall, Cameras, and Satellite Imagery

融合水位计、降雨、摄像头与卫星影像预测洪水阶段，规则推理层降低25%阶段震荡并提升宏F1。

[阅读原文](https://arxiv.org/abs/2611.38037)

## 内容

arXiv:2611.38037v1 Announce Type: cross
Abstract: Flood detection systems typically treat hydrometers, rainfall sensors, cameras, and satellite imagery as separate streams, which delays alerts and destabilizes stage transitions whenever a single sensor is noisy or unavailable. This work presents a multimodal forecasting framework fusing all four modalities into one temporal model, converting camera and satellite imagery into continuous depth signals learned alongside physical sensor readings. Unlike formulations that classify the current flood stage from concurrent readings, the system forecasts the stage several steps ahead from only past observations, removing the circularity between what the model observes and what it predicts. Six architectures (LSTM, GRU, TCN, Transformer, Random Forest, XGBoost) are compared under identical conditions across three forecast horizons, with early- and late-fusion variants and five-seed statistical testing throughout. Multimodal fusion significantly outperforms the best single-sensor baseline at short and medium horizons, though this advantage does not hold at every horizon, a finding reported directly rather than hidden behind a best-case result. A lightweight, rule-based reasoning layer requiring no training data reduces stage oscillations by 25% while improving macro F1, evaluated directly against real field data from a flood-prone site, not simulation alone. That evaluation surfaces a specific limitation: tree-based architectures, despite strong aggregate accuracy, fail to detect severe flood events at longer horizons, a blind spot invisible in the aggregate score but confirmed on genuine field measurements. A robustness evaluation shows the system tolerates missing readings far better than corrupted ones. These results demonstrate a forecasting system tested under realistic, imperfect conditions, not idealized simulation alone.
