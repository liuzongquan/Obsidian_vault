---
title: "Grazing Detection using Deep Learning and Sentinel-2 Time Series Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.14493"
tags: ["放牧检测", "Sentinel-2", "CNN-LSTM"]
---

# Grazing Detection using Deep Learning and Sentinel-2 Time Series Data

用Sentinel-2时序影像与CNN-LSTM集成做田块放牧二分类，五次划分平均F1为77%，可提升巡检命中率约5倍。

[阅读原文](https://arxiv.org/abs/2510.14493)

## 内容

arXiv:2510.14493v2 Announce Type: replace
Abstract: Grazing shapes both agricultural production and biodiversity, yet scalable monitoring of where grazing occurs remains limited. We study seasonal grazing detection from Sentinel-2 L2A time series: for each polygon-defined field boundary, April-October imagery is used for binary prediction (grazed / not grazed). We train an ensemble of CNN-LSTM models on multi-temporal reflectance features, and achieve an average F1 score of 77 percent across five validation splits, with 90 percent recall on grazed pastures. Operationally, if inspectors can visit at most 4% of sites annually, prioritising fields predicted by our model as not grazed yields about 5 times more confirmed non-grazing sites than random inspection. These results indicate that coarse-resolution, freely available satellite data can reliably steer inspection resources for conservation-aligned land-use compliance. Code and models have been made publicly available.
