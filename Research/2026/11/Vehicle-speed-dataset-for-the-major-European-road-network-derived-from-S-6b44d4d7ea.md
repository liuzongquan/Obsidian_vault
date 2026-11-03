---
title: "Vehicle speed dataset for the major European road network derived from Sentinel-2 imagery, 2022-2026"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.22116"
tags: ["Sentinel-2", "车速数据集", "遥感"]
---

# Vehicle speed dataset for the major European road network derived from Sentinel-2 imagery, 2022-2026

发布基于Sentinel-2影像的欧洲主要路网车辆速度数据集，覆盖2022-2026年。

[阅读原文](https://arxiv.org/abs/2608.22116)

## 内容

arXiv:2608.22116v2 Announce Type: replace
Abstract: The dataset provides individual vehicle speed observations on European E-roads: motorways, trunk roads, primary and secondary roads, as tagged in OpenStreetMap as e-road, for the years 2022-2026. Speeds are derived from Copernicus Sentinel-2 Level-2A satellite optical imagery using a processing pipeline that exploits the short, well-characterized acquisition delays between the blue (B02\_10m), green (B03\_10m), and red bands (B04\_10m) of the Sentinel-2 push-broom instrument. A moving vehicle appears at slightly displaced positions in the three bands, forming a moving echo. The detected displaced intensity peaks are linked into per-vehicle trajectories through a prediction-and-matching procedure. The resulting displacements are converted into ground speeds using publicly accessible inter-band time delays. Each record contains the trajectory geometry, per-channel displacements and headings, internal quality indicators, the estimated speed, the acquisition timestamp, and the source Sentinel-2 product identifier. The dataset is distributed as GeoPackage files, with one record per detected vehicle, and can support studies of traffic patterns, speed behavior, transport modeling, and the calibration of road network attributes at a continental scale.
