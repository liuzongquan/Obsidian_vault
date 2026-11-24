---
title: "EgoDepth-Bench: Benchmarking Metric Depth for Egocentric Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30734"
tags: ["EgoDepth", "度量深度", "第一视角"]
---

# EgoDepth-Bench: Benchmarking Metric Depth for Egocentric Manipulation

发布EgoDepth-Bench第一视角操作度量深度基准，含94万余同步样本，并显示微调显著降低AbsRel。

[阅读原文](https://arxiv.org/abs/2611.30734)

## 内容

arXiv:2611.30734v1 Announce Type: new
Abstract: We introduce EgoDepth-Bench, comprising 941,233 synchronized samples collected across 37 distinct physical environments. Each sample combines six calibrated RGB views with metric depth in the native fisheye view, reconstructed from five active-infrared stereo modules. A calibrated ball-bar confirms millimeter-level geometric accuracy, with a median error of 1.27 mm on a known sphere spacing. Environment-held-out splits enable evaluation of generalization to unseen environments. Across monocular, stereo, and multi-view models, the benchmark measures both depth accuracy and prediction coverage, including on hands and objects. Fine-tuning MapAnything on EgoDepth-Bench reduces metric AbsRel from 0.708 to 0.091 and scale-aligned AbsRel from 0.327 to 0.072 on unseen environments. These results demonstrate that EgoDepth-Bench provides effective supervision and enables rigorous evaluation of metric and relative depth estimation in egocentric manipulation. The project page provides the evaluation code and interactive RGB-depth sequences.
