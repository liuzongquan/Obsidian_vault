---
title: "A Unified Framework for License Plate Identification and Character-Recognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11289"
tags: ["车牌识别", "INT8量化", "Jetson"]
---

# A Unified Framework for License Plate Identification and Character-Recognition

统一车牌检测与字符识别框架，INT8 TensorRT在Jetson Orin Nano上mAP50 97.8%、147 FPS、端到端6.8ms。

[阅读原文](https://arxiv.org/abs/2611.11289)

## 内容

arXiv:2611.11289v1 Announce Type: cross
Abstract: This paper presents a unified framework for license plate detection and character recognition on low-power edge hardware. The proposed network uses a shared CSP-Darknet and PANet feature encoder with an anchor-free localization head and a RoIAlign-based sequence-recognition branch. Character decoding is performed directly on aligned feature maps, avoiding image-space plate cropping and a second recognition backbone. The model is trained on an AI-assisted dataset of approximately 37,000 manually verified images covering license plate layouts from all 50 United States. The dataset includes variations in illumination, viewpoint, weather, blur, occlusion, and plate design. The framework is converted to an INT8 TensorRT engine and evaluated on an NVIDIA Jetson Orin Nano with 8 GB memory. The INT8 model shows an mAP50 of 97.8% and a full-sequence accuracy of 90.7%. It records 147 FPS at 6.8 ms end-to-end latency, with 315 MB inference memory and 9.4 W average power consumption. Relative to the YOLOv8s+CRNN baseline, the proposed deployment provides a 7.1x throughput increase and a 77.8% reduction in allocated inference memory
