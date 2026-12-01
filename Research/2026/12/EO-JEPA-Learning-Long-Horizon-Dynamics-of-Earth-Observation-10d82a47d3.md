---
title: "EO-JEPA: Learning Long-Horizon Dynamics of Earth Observation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41220"
tags: ["EO-JEPA", "地球观测", "潜空间预测"]
---

# EO-JEPA: Learning Long-Horizon Dynamics of Earth Observation

提出EO-JEPA，将地球观测预测建模为动作条件潜空间世界模型，改善长时地表动态预测。

[阅读原文](https://arxiv.org/abs/2611.41220)

## 内容

arXiv:2611.41220v1 Announce Type: new
Abstract: Forecasting land-surface responses to weather over months to years remains challenging, particularly during droughts and heat extremes. Pixel-space models devote capacity to unpredictable visual variations, such as clouds and atmospheric noise, and often drift towards seasonal patterns during long autoregressive rollouts. We introduce EO-JEPA, which formulates earth observation forecasting as action-conditioned latent world modeling, representing the land surface as a latent state and meteorology as an exogenous conditioning signal. Predictions evolve entirely in latent space, with pixels decoded only at the output. EO-JEPA achieves the highest ENS among learned models on Extreme Summer and the 200- and 700-day EarthNet2021 tracks, improving by 1.7, 0.8, and 4.4 points, respectively. It also doubles the correlation between predicted and observed inter-annual vegetation changes under contrasting weather. Our work establishes latent-state rollout as a practical alternative to pixel-space autoregression for forecasting weather-dependent land-surface dynamics over extended horizons.
