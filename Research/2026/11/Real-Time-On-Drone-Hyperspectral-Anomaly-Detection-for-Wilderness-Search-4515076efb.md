---
title: "Real-Time On-Drone Hyperspectral Anomaly Detection for Wilderness Search and Rescue"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27017"
tags: ["高光谱异常检测", "无人机搜救", "边缘计算"]
---

# Real-Time On-Drone Hyperspectral Anomaly Detection for Wilderness Search and Rescue

面向野外搜救的在机高光谱异常检测流水线，单行处理约5.7ms以满足10ms采集间隔。

[阅读原文](https://arxiv.org/abs/2611.27017)

## 内容

arXiv:2611.27017v1 Announce Type: new
Abstract: Wilderness search-and-rescue (WSAR) teams use uncrewed aerial systems (UASs) to survey terrain for indicators of missing persons that are rare, blend into the background, or lack thermal signatures. Hyperspectral imaging (HSI) provides rich spectral information, but its high data volume challenges real-time on-drone processing. We present SABL, an edge-computing pipeline for on-drone Spectral Anomaly-Based Localization. SABL integrates hyperspectral streaming with exponentially moving Reed-Xiaoli (ERX) anomaly detection and DBSCAN spatial filtering to group pixel-level anomalies into candidate search regions. SABL is evaluated on data collected during a 10-day deployment with Quinhagak Search and Rescue (QSAR) in remote Alaska. It processes hyperspectral scanlines at 5.67-5.73 ms per line, meeting the camera's 10-ms acquisition interval; DBSCAN requires only 6.5-12.5 ms per 100-line update for filtering. SABL achieves approximately 56% and 99% object-level precision on QSAR-selected search indicators across two scenes, with corresponding recall of 55% and 29%, providing significant background filtering while identifying difficult-to-see anomalous search indicators.
