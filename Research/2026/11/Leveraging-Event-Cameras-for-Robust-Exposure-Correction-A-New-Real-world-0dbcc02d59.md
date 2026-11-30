---
title: "Leveraging Event Cameras for Robust Exposure Correction: A New Real-world Dataset and Method"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36875"
tags: ["REEC数据集", "事件相机", "曝光校正"]
---

# Leveraging Event Cameras for Robust Exposure Correction: A New Real-world Dataset and Method

发布1.11万对齐事件图像对的REEC数据集，并提出EvENet事件引导曝光校正网络。

[阅读原文](https://arxiv.org/abs/2611.36875)

## 内容

arXiv:2611.36875v1 Announce Type: new
Abstract: Existing exposure correction datasets, typically captured using conventional low dynamic range sensors, often suffer from irreversible information loss in severely under- or over-exposed regions. This limitation hinders the accuracy and robustness of image reconstruction, particularly in complex real-world scenarios. To address this challenge, we leverage the high dynamic range sensing capability of event cameras to better capture illumination variations under extreme exposure conditions. We introduce REEC, a large-scale, real-world dataset containing 11,100 spatially and temporally aligned event-image pairs, collected using a precisely calibrated, high-resolution hybrid-camera system. The dataset covers a wide range of exposure levels, scene types, and lighting conditions, serving as a resource for event-driven low-level vision research and applications. Building upon this dataset, we propose EvENet, an event-guided exposure correction network that employs exposure-aware cross-modal masks and a similarity-driven fusion strategy with information-theoretic motivation to integrate image and event modalities. Extensive experiments across diverse datasets demonstrate that our method significantly improves detail restoration under challenging lighting conditions, advancing the state of the art in event-guided exposure correction. Our project is available at https://github.com/zhangisland/EvENet.
