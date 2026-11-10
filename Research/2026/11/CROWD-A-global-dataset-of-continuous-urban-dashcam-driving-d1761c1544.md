---
title: "CROWD: A global dataset of continuous urban dashcam driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.01044"
tags: ["CROWD", "行车记录仪", "城市驾驶数据集"]
---

# CROWD: A global dataset of continuous urban dashcam driving

发布CROWD城市行车记录仪数据集，含3.6万小时片段与检测跟踪伪标签。

[阅读原文](https://arxiv.org/abs/2604.01044)

## 内容

arXiv:2604.01044v3 Announce Type: replace
Abstract: We introduce CROWD (City Road Observations With Dashcams), a manually curated dataset of ordinary, variable duration, temporally contiguous, unedited, front facing urban dashcam segments screened and segmented from publicly available YouTube videos. CROWD is designed to support cross-domain robustness and interaction analysis by prioritising routine driving and explicitly excluding crashes, crash aftermath, and other edited or incident-focused content. The release contains 107,407 segment records spanning 36,204.26 hours (82,484 unique uploads), covering 10,538 named inhabited places in 238 countries and territories across all six inhabited continents (Africa, Asia, Europe, North America, South America and Oceania), with segment level manual labels for time of day (day or night) and vehicle type. To lower the barrier for reproducible baseline analysis, we provide per-segment CSV files of automatic detections for all 80 MS-COCO classes produced with YOLOv11x, together with segment-local multi-object tracks generated with BoT-SORT; e.g. person, bicycle, motorcycle, car, bus, truck, traffic light, stop sign, etc. CROWD is distributed as video identifiers with segment boundaries and derived detection and tracking pseudo-labels, enabling reproducible research without redistributing the underlying videos. To support leakage-free evaluation, we also provide canonical splits grouped by source channel or by locality, and weights that balance the contribution of localities and countries.
