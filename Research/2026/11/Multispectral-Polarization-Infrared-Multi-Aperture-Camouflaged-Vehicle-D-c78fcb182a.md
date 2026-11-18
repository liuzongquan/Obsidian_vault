---
title: "Multispectral-Polarization-Infrared Multi-Aperture Camouflaged Vehicle Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22246"
tags: ["伪装车辆检测", "多孔径成像", "决策级融合"]
---

# Multispectral-Polarization-Infrared Multi-Aperture Camouflaged Vehicle Detection

提出光谱-偏振-红外三模态多孔径检测框架，用共识引导决策级融合，mAP达82.7%、延迟16毫秒。

[阅读原文](https://arxiv.org/abs/2611.22246)

## 内容

arXiv:2611.22246v1 Announce Type: new
Abstract: Camouflaged vehicle detection is challenging because camouflage suppresses discriminative cues across sensing modalities. Existing multimodal methods often require precise pixel-level registration and feature-level fusion, creating a trade-off between accuracy and latency. We propose a spectral-polarization-infrared tri-modal detection framework co-designed with a multi-aperture imaging setup to exploit complementary imaging physics. A consensus-guided decision-level fusion strategy combines cross-modal detections within bounded registration tolerances, reducing dependence on precise alignment while maintaining accuracy and real-time performance. We construct a tri-modal camouflaged vehicle dataset containing infrared, polarization, and spectral data. Experiments show that the proposed method achieves 82.7% mean Average Precision (mAP) with an end-to-end latency of 16 ms, outperforming representative feature-level fusion approaches. On the public MID-1K dataset, the framework generalizes to RGB-Depth-Infrared modalities without architectural modification and improves mAP@0.5 by 5.7% over state-of-the-art methods. These results demonstrate the potential of decision-level consensus fusion and multi-aperture sensing for robust and deployable camouflaged vehicle detection.
