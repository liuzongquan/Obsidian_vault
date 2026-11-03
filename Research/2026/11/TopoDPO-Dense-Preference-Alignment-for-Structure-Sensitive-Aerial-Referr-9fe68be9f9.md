---
title: "TopoDPO: Dense Preference Alignment for Structure-Sensitive Aerial Referring Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01551"
tags: ["TopoDPO", "航拍分割", "偏好对齐"]
---

# TopoDPO: Dense Preference Alignment for Structure-Sensitive Aerial Referring Segmentation

提出TopoDPO拓扑感知稠密偏好对齐，用连通域差异挖掘偏好对，改进航拍指代分割结构指标。

[阅读原文](https://arxiv.org/abs/2611.01551)

## 内容

arXiv:2611.01551v1 Announce Type: cross
Abstract: Preference optimization for multimodal segmentation faces a granularity mismatch: dense masks contain spatially heterogeneous preference signals, whereas image-level objectives assign one shared nonlinear weight to all spatial margins. We introduce TopoDPO, a topology-aware dense preference alignment framework for structure-sensitive aerial referring segmentation. Topo-Prior mines informative preference pairs using connected-component discrepancy and macro-corner recall, while the dense objective applies the preference penalty to each local margin before spatial aggregation against a frozen supervised reference. On Topo-RS-Hard, a 4590-instance structural stress set, TopoDPO improves intersection over union (IoU) from 50.91% to 51.24% over image-level direct preference optimization (DPO) and reduces Betti-0 error from 1.34 to 0.90; paired image-cluster bootstrap intervals against image-level DPO exclude zero for all five reported metrics. Matched supervised controls and a complete factorial analysis separate the effects of topology-aware pair mining, localized correction, and dense reference-relative preference weighting. An unfiltered stratification over all 39,244 validation records further shows the clearest structural gains on samples with moderate or severe pre-alignment component-count errors. The code is publicly available at: https://github.com/phy709/TopoDPO.
