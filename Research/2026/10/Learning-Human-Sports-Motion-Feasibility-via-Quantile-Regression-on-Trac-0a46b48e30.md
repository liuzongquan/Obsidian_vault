---
title: "Learning Human Sports Motion Feasibility via Quantile Regression on Tracking Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36183"
tags: ["TTA", "分位回归", "体育追踪"]
---

# Learning Human Sports Motion Feasibility via Quantile Regression on Tracking Data

用条件分位回归估计球员到达时间下界，在世界杯追踪数据上优于物理基线模型。

[阅读原文](https://arxiv.org/abs/2610.36183)

## 内容

arXiv:2610.36183v1 Announce Type: new
Abstract: We study time-to-arrival (TTA) in sports: the shortest plausible time a player needs to reach an arbitrary location on the pitch given their current kinematic state, estimated as the lower envelope of observed locomotion times. Rather than modeling space ownership through position density estimation or closed-form physics-based models, we cast TTA as a conditional quantile regression problem, estimating the lower quantile of locomotion time so the model learns a player's lower-envelope arrival time. We train the model on optical tracking data from all 64 matches of the PFF FC FIFA World Cup 2022 dataset, and evaluate a lightweight multilayer perceptron against six player-motion models from the literature, re-expressed as TTA predictors, and a learned reachable- hull baseline. Across our evaluation metrics, the MLP consistently outperforms every physics-based baseline. To probe the generality of the learned locomotion model, we further evaluate it on basketball tracking data and a single-game NFL tracking dataset, analyzing the transferability of player motion dynamics across sports. Our project is available at https://github.com/mguti97/TTA-Quantile.
