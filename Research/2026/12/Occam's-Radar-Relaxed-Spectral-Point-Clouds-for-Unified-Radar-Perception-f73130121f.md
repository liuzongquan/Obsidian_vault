---
title: "Occam's Radar: Relaxed Spectral Point Clouds for Unified Radar Perception"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03962"
tags: ["雷达感知", "谱点云", "K-Radar"]
---

# Occam's Radar: Relaxed Spectral Point Clouds for Unified Radar Perception

提出松弛谱点云输入，指出距离-多普勒图无需阈值，两数据集全部指标达最优且存储降5至29倍。

[阅读原文](https://arxiv.org/abs/2612.03962)

## 内容

arXiv:2612.03962v1 Announce Type: new
Abstract: Input representations for radar perception are poorly suited to deep learning. Dense spectral tensors are voluminous, rarely exist in full on the radar chip, differ between sensors, and have driven architectures tailored to one input form and sensor. Conventional radar point clouds avoid these problems, but the strict, classical constant false alarm rate (CFAR) thresholds behind them discard information that learning could exploit. We argue that the processing chain producing them is a better basis for radar perception than dense tensors, as long as it is relaxed for learning. Using recently proposed spectral point clouds, we study how far range-Doppler (RD) and angle selection can be relaxed on K-Radar and RADIal. From this study, we derive principles for generating inputs for learning-based, unified radar perception, which let the network rather than the chain decide which returns matter. We find that the RD map needs no threshold, as detection improves well past the conventional operating point and holds up to the full map, whereas it peaks at a handful of top-k angles per RD cell. The resulting relaxed spectral point clouds need neither CFAR nor per-sensor tuning. With an off-the-shelf detector, they outperform both conventional point clouds and methods built on dense tensors, setting a new state of the art on every metric of both datasets with 5 to 29x less storage than dense tensors. Since they take one form for every radar, we also train, to our knowledge, the first detector on spectral data from two different radars, and it is on par with per-dataset detectors.
