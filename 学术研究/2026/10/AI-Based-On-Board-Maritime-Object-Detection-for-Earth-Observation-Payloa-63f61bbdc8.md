---
title: "AI-Based On-Board Maritime Object Detection for Earth Observation Payload Data Reduction on Versal Embedded Hardware"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12182"
tags: ["船舶检测", "YOLOX", "嵌入式部署"]
---

# AI-Based On-Board Maritime Object Detection for Earth Observation Payload Data Reduction on Versal Embedded Hardware

研究星载船舶检测用于地球观测数据减量，训练YOLOX-S并部署Versal DPU，提出多种下传模式。

[阅读原文](https://arxiv.org/abs/2610.12182)

## 内容

arXiv:2610.12182v1 Announce Type: cross
Abstract: Very-high-resolution Earth-observation satellites acquire more data than they can store and downlink, while in maritime surveillance the vessels cover a tiny fraction of each scene. We study onboard vessel detection as a way to select what is downlinked, which reduces the data according to its content rather than coding every pixel; it is complementary to conventional onboard compression. The work follows three axes. (i) Data and algorithm: a controlled dataset is generated from 68 annotated Maxar scenes with 43 vessel classes, and a YOLOX-S detector is trained on it. (ii) Embedded deployment: the detector is quantized and deployed on the DPU of a Versal VC1902, with a limited loss of detection quality and a processing time of a few seconds per scene. (iii) Data reduction: we propose several downlink modes, from metadata only (box, class and score of each detection) to image crops around vessels, tiles holding detections, or the whole scene with a degraded background, and estimate from the measured detection errors the trade-off each offers between the vessels kept and the volume downlinked. On our dense harbor and coastal scenes, tiles keep 98% of the vessels with 29% of the scene volume, and crops 83% with 3%.
