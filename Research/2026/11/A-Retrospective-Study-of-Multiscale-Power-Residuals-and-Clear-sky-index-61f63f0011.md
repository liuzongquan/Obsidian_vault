---
title: "A Retrospective Study of Multiscale Power Residuals and Clear-sky-index Persistence for Four-hour Photovoltaic Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37438"
tags: ["光伏预测", "CIFT", "残差"]
---

# A Retrospective Study of Multiscale Power Residuals and Clear-sky-index Persistence for Four-hour Photovoltaic Forecasting

提出置信加权新息通量传输CIFT修正四小时光伏功率预测，在澳比16个提前期上较智能持续性误差降低33.6%-35.5%。

[阅读原文](https://arxiv.org/abs/2611.37438)

## 内容

arXiv:2611.37438v1 Announce Type: new
Abstract: An hourly irradiance forecast may miss a power drop recorded by a photovoltaic meter. A four-hour forecast must then decide how much of that departure to carry into each future quarter. Confidence-weighted innovation flux transport (CIFT) measures the signed departure from a shared weather-conditioned power response at past times. It corrects the target-time response with four residual summaries and mixes this estimate with the latest daylight power-to-envelope ratio projected onto the target's solar envelope. We evaluated 16 quarter-hour leads at eight Australian plants and ten Belgian provincial aggregates in three retrospective periods. In eight-epoch matched refits, four residual scales reduced daylight capacity-normalized mean absolute error by 0.21--0.31 percentage points relative to one scale. Adding the solar-index candidate to the tested residual path reduced error by a further 0.45--0.58 points. Unrestricted forward coefficients improved on exponential attenuation in period II. The three-seed CIFT forecast reduced absolute error by 33.6--35.5\% relative to smart persistence. Pooling all 16 leads, three-seed CIFT reduced nMAE relative to LightGBM by 0.207, 0.006 and 0.025 capacity percentage points in periods I--III, and the paired interval separates in period I. The structural refits support carrying recent power information forward, with the benefit of a particular decay law varying across periods.
