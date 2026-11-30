---
title: "A Unified Benchmark and Modality-Adaptive Network for Day-Night Drone-View Geo-Localization Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25778"
tags: ["IRVSGeo", "无人机地理定位", "跨模态"]
---

# A Unified Benchmark and Modality-Adaptive Network for Day-Night Drone-View Geo-Localization Tasks

发布可见光/红外/卫星对齐的无人机地理定位基准IRVSGeo及模态自适应网络MASTR-Net。

[阅读原文](https://arxiv.org/abs/2607.25778)

## 内容

arXiv:2607.25778v2 Announce Type: replace
Abstract: Most existing drone-view geo-localization (DVGL) benchmarks collect aerial images under limited illumination variations and lack geographically aligned multimodal data, which encompass visible aerial, infrared aerial, and satellite reference images captured at identical geographic locations. To evaluate the cross-modality generalizability of DVGL methods for day-night tasks, researchers commonly train models on a visible benchmark and test them on an independent infrared benchmark. This protocol relies on cross-dataset transfer, which makes it difficult to systematically evaluate DVGL methods during the day and at night within a unified benchmark. To address this limitation, a real-world cross-modality DVGL benchmark termed IRVSGeo is introduced, which involves visible aerial, infrared aerial, and satellite reference images. IRVSGeo contains 26,460 images collected from 8,820 geographic locations across four representative scene categories, which include cropland, forest, urban, and coastal areas. Each location provides one visible aerial image captured under diverse illumination conditions, one infrared aerial image, and one corresponding satellite reference image. Furthermore, the modality-adaptive state-space transport relation network (MASTR-Net) is proposed, which not only supports conventional unimodal training and inference, but also enables joint training of multimodal query or gallery images for modality-adaptive unimodal inference, namely using visible aerial images for daytime geo-localization tasks, and infrared aerial images for nighttime geo-localization tasks when visible observations are unavailable. Extensive experiments demonstrate that MASTR-Net outperforms state-of-the-art methods on IRVSGeo across various tasks and achieves competitive results on two infrared benchmarks, IR-VL328 and CVGL-RGBT.
