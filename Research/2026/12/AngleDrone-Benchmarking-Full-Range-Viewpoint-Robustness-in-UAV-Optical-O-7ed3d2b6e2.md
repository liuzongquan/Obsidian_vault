---
title: "AngleDrone: Benchmarking Full-Range Viewpoint Robustness in UAV Optical Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01321"
tags: ["AngleDrone", "无人机检测", "视角鲁棒"]
---

# AngleDrone: Benchmarking Full-Range Viewpoint Robustness in UAV Optical Object Detection

提出AngleDrone基准，覆盖0至90度俯仰角共99,271张图像，评估13个实时检测器并发现不同视角下类别检测表现差异明显。

[阅读原文](https://arxiv.org/abs/2612.01321)

## 内容

arXiv:2612.01321v1 Announce Type: new
Abstract: Object detection benchmarks for unmanned aerial vehicles (UAVs) cover limited viewing angles, making it difficult to assess how detectors perform across viewpoints. We present AngleDrone, a benchmark for optical detection of traffic objects across pitch angles from $0^\circ$ to $90^\circ$. AngleDrone integrates seven subsets from six public datasets and harmonizes their annotations into eight object categories. It contains 99,271 images and 2,198,848 annotated instances across four viewpoint domains: grazing, low-oblique, high-oblique, and near-nadir. We evaluate thirteen real-time detectors, including YOLO and RT-DETR models. Detection performance varies substantially across viewpoint domains, with accuracy increasing toward nadir for cars and decreasing for pedestrians and cyclists. To examine how geometry relates to these patterns, we compute the normalized projected silhouette area (NPSA) of representative 3D models for the three categories. NPSA measures the orthographic silhouette area at a given view relative to the largest silhouette area of the same model over the sampled views. The resulting profiles follow the overall direction of the corresponding detection trends. AngleDrone provides a protocol for evaluating detector performance across the full pitch-angle range and examining how viewpoint sensitivity varies by category.
