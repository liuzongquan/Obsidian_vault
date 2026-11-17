---
title: "Region-VAD: Video Anomaly Localization and Detection via Region Selection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21132"
tags: ["Region-VAD", "视频异常定位", "区域选择"]
---

# Region-VAD: Video Anomaly Localization and Detection via Region Selection

先在冻结基础模型token网格上搜索变化最大的矩形区域再打分，仅训练池化与时间头，UCF-Crime定位达SOTA。

[阅读原文](https://arxiv.org/abs/2611.21132)

## 内容

arXiv:2611.21132v1 Announce Type: new
Abstract: Anomalies are local events, yet weakly supervised video anomaly detection scores them globally. Most methods pool an entire frame into a single vector, rank frames by that vector, and derive a location afterwards as a saliency map of the score. Full-frame pooling mixes the anomaly with its background, so a detector can reach competitive benchmark scores from scene context without being able to show where in the scene the anomaly occurs. We introduce Region-VAD, which first selects a region and then detects the anomaly from that region alone. Region-VAD selects an explicit rectangle over the tokens of a frozen foundation model and scores anomalousness only from the tokens inside the box, through attention pooling followed by a standard temporal head. The rectangle is not learned, it is the box in which the frozen tokens change most between consecutive segments, in all four feature projections of the encoder, and it is found by exhaustive search over the rectangles of the token grid. Only the pooling and the temporal head are trained, from video-level labels without boxes, masks or frame-level annotations, and no trained component reads a token outside the selected region. Experiments on five datasets, with one localizer configuration shared by all datasets and backbones, show that Region-VAD achieves state-of-the-art anomaly localization on UCF-Crime and MSAD at competitive detection performance.
