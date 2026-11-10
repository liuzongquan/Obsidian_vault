---
title: "PTC-IoU: CPU-Friendly Detection Quality Estimation for Edge Video Analytics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12405"
tags: ["PTC-IoU", "边缘视频", "检测质量"]
---

# PTC-IoU: CPU-Friendly Detection Quality Estimation for Edge Video Analytics

提出CPU友好的预测时序一致性IoU，用于边缘视频分析检测质量估计并降低能耗。

[阅读原文](https://arxiv.org/abs/2611.12405)

## 内容

arXiv:2611.12405v1 Announce Type: new
Abstract: An edge video analytics system must estimate the quality of local detections since there are no ground-truth labels available during runtime. Detectors usually provide confidence scores for their results, but these scores can not reveal every missed object or misplaced bounding box. So a quality estimator is necessary to provide a decision signal indicating which frame has potential detection failures that need to be escalated to a more powerful model in the cloud. Neural network based estimators add workload to the GPU already running detection, while CPU capacity may remain available. We present Predictive Temporal Consistency IoU (PTC-IoU), which moves this workload to CPU by compacting detection boxes histories to support deterministic result scoring. Comparing to neural counterparts, experiments on representative edge hardware, Nvidia Jetson Orin Nano, show that our method reduced per-frame estimator latency from 10.3 ms for neural counterparts to 2.2 ms (4.7x faster), increased pipelined throughput by 13.6%, and cuts estimator energy consumption by up to 95%, while maintaining competitive final detection quality verified on multiple datasets.
