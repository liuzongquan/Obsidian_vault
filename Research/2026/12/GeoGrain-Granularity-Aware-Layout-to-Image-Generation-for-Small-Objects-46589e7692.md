---
title: "GeoGrain: Granularity-Aware Layout-to-Image Generation for Small Objects in Remote Sensing Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38211"
tags: ["GeoGrain", "遥感图像生成", "小目标"]
---

# GeoGrain: Granularity-Aware Layout-to-Image Generation for Small Objects in Remote Sensing Imagery

提出粒度感知布局到图像生成框架GeoGrain，遥感小目标生成AP较最强基线提升18.6点。

[阅读原文](https://arxiv.org/abs/2611.38211)

## 内容

arXiv:2611.38211v1 Announce Type: new
Abstract: Layout-to-image (L2I) generation for remote sensing imagery requires realistic small objects aligned with prescribed oriented bounding boxes (OBBs). However, global box descriptions in prior L2I methods leave local geometry within image-token regions implicit. Coarse, uniform latent grids may also represent small objects with only one or a few image tokens. Together, these constraints hinder the generation of small objects with accurate shapes and orientations. To address these limitations, we present GeoGrain, a granularity-aware L2I framework for precise small-object control in remote sensing imagery. GeoGrain introduces (i) Granularity-Aware Geometry Encoding (GAGE), which constructs layout tokens from global OBB descriptions with local geometric conditions at image-token positions, and (ii) Granularity-Aware Token Expansion (GATE), which subdivides image-token grid cells overlapping the input OBBs, producing finer image tokens while retaining coarse tokens elsewhere. GAGE encodes local OBB geometry on the resulting mixed-resolution grid, aligning each layout token with its corresponding image token. Experiments on the oriented small-object detection datasets SODA-A and AI-TOD-R demonstrate state-of-the-art layout fidelity alongside high generation quality. On these datasets, GeoGrain improves AP over the strongest baseline by 18.6 and 6.3 points, respectively, reaching AP comparable to that measured on real images. Data augmentation with our generated images also improves downstream detection and outperforms augmentation with images from the baselines.
