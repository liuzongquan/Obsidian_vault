---
title: "AE-UAV: An Air-to-Air Event Camera Dataset for UAV Detection and Tracking with Continuous-Time Annotations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.14726"
tags: ["AE-UAV", "事件相机", "UAV数据集"]
---

# AE-UAV: An Air-to-Air Event Camera Dataset for UAV Detection and Tracking with Continuous-Time Annotations

发布空对空事件相机UAV检测跟踪数据集，含178段1280x720序列，用三次B样条提供任意时刻连续时间标注。

[阅读原文](https://arxiv.org/abs/2607.14726)

## 内容

arXiv:2607.14726v2 Announce Type: replace
Abstract: Perceiving unmanned aerial vehicles (UAVs) from another UAV is essential for aerial avoidance, interception, and counter-UAV operations. Event cameras suit this task because of their microsecond temporal resolution and high dynamic range. However, existing event-based UAV datasets were mostly recorded by static or ground-based observers, and their targets are annotated only at fixed frame rates. We present AE-UAV, an air-to-air event camera dataset collected from a flying UAV for detection and tracking. It contains 178 sequences of event data at 1280x720 resolution covering daytime and nighttime flights under three motion geometries. A continuous-time annotation framework based on cubic B-spline interpolation provides ground-truth boxes at arbitrary timestamps and a label for every event. Hold-out experiments confirm a median interpolation error of 2.19 pixels, reducing the piecewise-constant baseline error by 74\%. We benchmark six detectors and six trackers across illumination and motion conditions. The results show that nighttime and head-on scenarios are the hardest cases for detectors. A cross-rate generalization study further shows that learned trackers lose their accuracy when the test aggregation rate differs from the training rate. The dataset will be publicly released at https://github.com/MSP-xEN/AE-UAV.
