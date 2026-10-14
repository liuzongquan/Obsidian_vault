---
title: "OmniRaindrop: A Comprehensive Benchmark for Dual-Focused Raindrop Removal under Day and Night Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.17719"
tags: ["OmniRaindrop", "去雨滴", "3D重建"]
---

# OmniRaindrop: A Comprehensive Benchmark for Dual-Focused Raindrop Removal under Day and Night Scenes

提出昼夜双聚焦去雨滴数据集与基准OmniRaindrop，覆盖2D与3D。

[阅读原文](https://arxiv.org/abs/2510.17719)

## 内容

arXiv:2510.17719v3 Announce Type: replace
Abstract: Adherent raindrops on camera lenses are a pervasive source of real-world image degradation, undermining outdoor visual perception for downstream applications such as robotics and 3D scene reconstruction. However, most existing raindrop datasets and methods target only background-focused 2D images, overlooking the equally common raindrop-focused case and the impact of raindrops on 3D scene reconstruction. Moreover, they are almost exclusively daytime, lacking the complex artificial lighting and reflections of nighttime raindrop scenes. To address these issues, we introduce OmniRaindrop, a real-world dataset and benchmark that jointly evaluates 2D raindrop removal and 3D scene reconstruction across raindrop-focused and background-focused captures, under both daytime and nighttime conditions. OmniRaindrop provides spatially aligned raindrop-focused, background-focused, and rain-free ground-truth image sets: a 2D subset of 15,186 aligned pairs/triplets and a 3D subset of 40 real-world scenes evenly split between day and night, totaling 3,822 multi-view images. On top of this data, the benchmark traces how raindrop degradation propagates from 2D restoration to 3D reconstruction by testing representative restoration methods and their effects on pose estimation, point cloud initialization, and 3DGS optimization. Comprehensive experiments reveal that raindrop-focused scenes are substantially harder than background-focused ones, and that errors in 2D restoration and pose/point cloud initialization cascade into degraded 3D reconstruction, pointing to clear directions for more robust 2D restoration and 3DGS design. Building on the dataset, we have organized two consecutive NTIRE challenges (2025 and 2026) on Day and Night Raindrop Removal for Dual-Focused Images.
