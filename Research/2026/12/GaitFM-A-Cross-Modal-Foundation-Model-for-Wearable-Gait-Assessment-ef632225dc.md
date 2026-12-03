---
title: "GaitFM: A Cross-Modal Foundation Model for Wearable Gait Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01684"
tags: ["GaitFM", "步态评估", "IMU"]
---

# GaitFM: A Cross-Modal Foundation Model for Wearable Gait Assessment

提出GaitFM跨模态基础模型，从预训练视觉模型迁移知识并利用约4000名参与者、140万步态窗口数据预训练，在17项步态任务上优于端到端模型并支持设备端推理。

[阅读原文](https://arxiv.org/abs/2611.01684)

## 内容

arXiv:2611.01684v2 Announce Type: replace
Abstract: Gait assessment supports the diagnosis, monitoring, and prognosis of neurological and musculoskeletal disorders. Wearable inertial measurement units (IMUs) offer a low-cost approach to automated gait assessment. However, IMU measurements vary across populations, body locations, and device configurations, while existing deep learning models are often developed using small, task- and configuration-specific datasets, limiting their generalizability across diverse clinical conditions and real-world settings. We present GaitFM, a cross-modal foundation model for IMU-based gait assessment that transfers knowledge from pretrained vision models and learns from large-scale unlabeled sensor data. We pretrain and evaluate GaitFM on a curated dataset comprising about 4,000 participants and 1.4 million gait windows across diverse clinical and daily conditions, sensor modalities, and body locations. Across 17 gait tasks, including 3 gait parameter estimation tasks, 13 disease and abnormality diagnosis tasks, and 1 clinical outcome prediction task, GaitFM benefits from visual pretraining and outperforms existing end-to-end models. GaitFM generalizes across sensor configurations and body locations used in clinical systems and everyday wearable devices and supports low-latency on-device inference. We further demonstrate two applications of GaitFM: zero-shot extraction of gait features that provide predictive information beyond demographic covariates and retrieval of clinically similar cases to support clinician review. Our analyses show that visual knowledge transfer helps GaitFM capture local gait patterns and intersensor-modality dependencies, improves downstream data efficiency, and produces increasing gains as the visual backbone scales. Together, these findings establish visual knowledge transfer as an effective strategy for mitigating data scarcity in wearable sensing and clinical applications.
