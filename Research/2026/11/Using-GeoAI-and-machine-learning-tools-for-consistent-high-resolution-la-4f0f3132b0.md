---
title: "Using GeoAI and machine learning tools for consistent high-resolution land cover mapping based on time-series NAIP imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04470"
tags: ["GeoAI", "土地覆盖制图", "NAIP影像"]
---

# Using GeoAI and machine learning tools for consistent high-resolution land cover mapping based on time-series NAIP imagery

结合预训练U-Net与SAM，对NAIP时序航拍影像生成1米分辨率土地覆盖图，总体精度0.887。

[阅读原文](https://arxiv.org/abs/2611.04470)

## 内容

arXiv:2611.04470v1 Announce Type: new
Abstract: High-resolution land-cover maps support ecological monitoring, but consistent historical time series remain scarce because aerial imagery varies across years and sensors. We developed a dual-track workflow to produce temporally coherent 1-m land-cover maps from National Agricultural Imagery Program (NAIP) imagery without historical training samples. For higher-quality imagery from 2009-2017, we used a pretrained U-Net/ResNet-34 model and refined boundaries with the Segment Anything Model (SAM). For lower-quality imagery from 2004-2008, we reconstructed land cover through an NLCD-based spatiotemporal bridging and label back-casting pipeline. Evaluation across six counties in North Carolina and Pennsylvania yielded overall accuracies of 0.887 (2014), 0.886 (2017), and 0.733 (2004). Structure, Water, Wetland, and Cropland consistently achieved high F1-scores. The workflow integrates GeoAI and multiple data sources to address temporal heterogeneity in historical aerial imagery, supporting high-resolution land-change analysis and landscape planning across the conterminous United States.
