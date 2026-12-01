---
title: "SNN-STEM: Towards High-Performance Aerial Object Detection with Frequency-Enhanced Spiking Neural Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41219"
tags: ["SNN-STEM", "脉冲神经网络", "航拍检测"]
---

# SNN-STEM: Towards High-Performance Aerial Object Detection with Frequency-Enhanced Spiking Neural Networks

提出SNN-STEM，用频率增强模块补偿脉冲神经网络高低频信息损失，提升航拍目标检测。

[阅读原文](https://arxiv.org/abs/2611.41219)

## 内容

arXiv:2611.41219v1 Announce Type: new
Abstract: Object detection from unmanned aerial vehicles (UAVs) is an important task in edge intelligence, but UAVs' endurance is severely limited by the high energy consumption of conventional Artificial Neural Networks (ANNs). While Spiking Neural Networks (SNNs) offer a promising, energy-efficient alternative, an accuracy gap remains in complex aerial scenes. In this paper, we identify that this gap may derive from the intrinsic frequency-domain properties of spiking neurons: they act as a temporal low-pass filter, attenuating high-frequency information crucial for encoding precision, and as a spatial "low-cut" filter, eroding low-frequency components vital for representing prevalent small objects in aerial imagery. To overcome these challenges, we propose SNN-STEM: spatial and temporal enhancement modules. Our temporal module enriches input with multi-frequency cues via a novel RGB-F encoding, while our spatial module supplements attenuated low-frequency signals using a frequency-aware shortcut. Extensive experiments on the VisDrone and VHR-10 datasets demonstrate that SNN-STEM consistently boosts the performance of state-of-the-art SNN detectors with minimal overheads. In particular, the enhanced SpikeYOLO models improve both mAP50 and mAP50:95 on VHR-10, supporting the effectiveness of SNN-STEM for high-performance, energy-efficient aerial object detection.
