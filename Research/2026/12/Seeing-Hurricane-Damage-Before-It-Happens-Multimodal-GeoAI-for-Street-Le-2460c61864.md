---
title: "Seeing Hurricane Damage Before It Happens: Multimodal GeoAI for Street-Level Prediction and Visualization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00626"
tags: ["GeoAI", "飓风损害", "街景预测"]
---

# Seeing Hurricane Damage Before It Happens: Multimodal GeoAI for Street-Level Prediction and Visualization

提出三阶段GeoAI框架，用灾前街景与基础模型嵌入预测飓风损害。

[阅读原文](https://arxiv.org/abs/2612.00626)

## 内容

arXiv:2612.00626v1 Announce Type: cross
Abstract: Hurricane damage varies sharply between neighboring streets. Street-view damage research nonetheless remains retrospective, and preparedness products such as Federal Emergency Management Agency (FEMA) flood maps are not designed to separate damage on adjacent streets. We present a three-stage GeoAI framework that uses pre-disaster street-view imagery, 10-m AlphaEarth foundation-model embeddings, National Hurricane Center forecasts, and geospatial context to predict damage severity (Stage A), generate a severity-conditioned post-disaster image of each street (Stage B), and rank streets for inspection (Stage C) before landfall. On Hurricane Milton (2,556 located pre- and post-event panoramas at Horseshoe Beach, Florida), pre-event information recovers 93% of the macro-F1 of a model that sees the post-disaster image, and the AlphaEarth embedding is the strongest single source. Street-segment rankings reach a Spearman $\rho$ of 0.79, whereas FEMA flood zones show no positive association with damage ($\rho$ = $-$0.27; 95% CI $-$0.57 to 0.06). On Hurricane Ian (4,078 samples across Lee County), pre-event models recover 86--93% of the post-disaster model on the 886 samples with pre-event street views and rank spatial blocks at $\rho$ = 0.83, against 0.47 for flood zones. Part of this skill follows the spatial gradient of damage. When whole units are held out by region with a 60-m buffer, the embedding still ranks units at $\rho$ = 0.61 and 0.64, and the continuous score of a model trained only on Ian ranks Milton's street segments at $\rho$ = 0.70--0.72, although its class assignments do not transfer. Severity conditioning raises the severity consistency of generated scenarios while keeping the depicted street. Learned pre-event rankings complement regulatory maps by prioritizing streets within the exposure that those maps define.
