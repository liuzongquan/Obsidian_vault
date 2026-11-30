---
title: "UltimateFlow: Frame-Guided Event Optical Flow with Depth Foundation Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36861"
tags: ["UltimateFlow", "事件光流", "深度先验"]
---

# UltimateFlow: Frame-Guided Event Optical Flow with Depth Foundation Priors

UltimateFlow用冻结RGB光流网初始化并由事件估计器细化，在DSEC光流基准以EPE 0.554排名第一。

[阅读原文](https://arxiv.org/abs/2611.36861)

## 内容

arXiv:2611.36861v1 Announce Type: new
Abstract: Event cameras capture fast motion and extreme lighting where frame cameras fail, making event-based optical flow essential for agile robots and autonomous driving. Since events vanish in static and untextured regions, recent methods fuse them with RGB frames. However, current fusion methods are only marginally better than using events alone. In this paper, we introduce UltimateFlow, which rethinks how frames should be used for event-based optical flow. Rather than fusing frame features, we utilize a frozen RGB optical flow network, built on a depth foundation model, to provide an initial flow estimate and a per-pixel reliability map. A recurrent event-based estimator, built on an event depth foundation model, then refines this estimate without requiring additional labels. UltimateFlow achieves state-of-the-art results on the DSEC optical flow benchmark, ranking first of 39 entries with an endpoint error (EPE) of 0.554.
