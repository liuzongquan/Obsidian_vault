---
title: "Altitude-Adaptive UAV-to-Map Image Matching for Aerial Geo-Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.23872"
tags: ["无人机定位", "高度自适应", "视觉匹配"]
---

# Altitude-Adaptive UAV-to-Map Image Matching for Aerial Geo-Localization

提出高度自适应无人机-to-map图像匹配，用相对高度先验归一化尺度，R@1提升50.68个百分点。

[阅读原文](https://arxiv.org/abs/2602.23872)

## 内容

arXiv:2602.23872v5 Announce Type: replace
Abstract: Matching downward-looking unmanned aerial vehicle (UAV) images to georeferenced satellite or aerial map tiles supports map-based geo-localization when direct positioning signals are degraded or unavailable. Variations in UAV altitude change the observed ground footprint and create a scale mismatch between query images and fixed-scale map references. We address this problem with an altitude-adaptive aerial geo-localization framework. The framework estimates relative altitude from a single image using a frequency-domain representation and regression-as-classification. The predicted altitude-class center defines a scale prior that guides query normalization toward the canonical map scale before full-gallery visual place recognition. A footprint-adaptive margin classifier (FAMC) adjusts training margins according to footprint overlap. Experiments on two synthetic and two real-flight datasets show that, at the 100 m localization threshold, altitude adaptation improves average R@1 and R@5 by 50.68 and 47.20 percentage points, respectively, for our visual place recognition module compared with the same retrieval pipeline without altitude normalization. These results show that a relative-altitude-derived scale prior improves cross-altitude UAV-to-map image matching in the evaluated regions and camera settings.
