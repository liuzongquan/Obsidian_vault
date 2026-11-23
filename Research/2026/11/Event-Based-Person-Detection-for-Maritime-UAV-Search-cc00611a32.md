---
title: "Event-Based Person Detection for Maritime UAV Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23088"
tags: ["RVT-T", "事件相机", "海上搜救"]
---

# Event-Based Person Detection for Maritime UAV Search

用v2e生成合成事件，比较RVT-T与YOLOv8n/RT-DETR；RVT-T在100ms曝光下AP50:95达15.63%，Jetson上约136ms/2.02J。

[阅读原文](https://arxiv.org/abs/2611.23088)

## 内容

arXiv:2611.23088v2 Announce Type: replace
Abstract: Maritime search and rescue requires locating people in the water quickly, motivating the use of UAVs to survey the search area. During flight, camera motion and the longer exposures used in low light can blur small targets and hinder person detection. Event cameras record brightness changes as they occur, reducing the motion blur associated with longer exposure times. We investigate their use for maritime person detection by generating synthetic events using the v2e event simulator from public MOBDrone rescue videos and retaining the existing annotations. We compare the recurrent vision transformer model RVT-T with YOLOv8n and RT-DETR-R18 trained on exposure-matched images. On 843 test samples from held-out recordings, RVT-T achieves 15.63% person AP50:95, compared with 6.89% for YOLOv8n and 9.44% for RT-DETR-R18 under 100 ms synthetic exposure. Increasing exposure times from 50 to 200 ms progressively reduces frame-based detection accuracy, widening the gap to the event model. To evaluate the feasibility of on-board processing, we deploy our detector on a Jetson Orin Nano platform. The RVT-T model retains its accuracy and requires approximately 136 ms and 2.02 J per sample, allowing real-time processing on the UAV.
