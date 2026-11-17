---
title: "Spatial Calibration of Diffuse LiDARs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 63
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.06531"
tags: ["漫射LiDAR", "空间标定", "RGB对齐"]
---

# Spatial Calibration of Diffuse LiDARs

提出漫射ToF LiDAR的逐像素足迹与灵敏度标定方法，为LiDAR-RGB融合提供显式对应，在TMF8828上验证。

[阅读原文](https://arxiv.org/abs/2603.06531)

## 内容

arXiv:2603.06531v2 Announce Type: replace
Abstract: Diffuse direct time-of-flight LiDARs report per-pixel depth histograms formed by aggregating photon returns over a wide instantaneous field of view, violating the single-ray assumption behind standard LiDAR-RGB calibration. We present a simple spatial calibration procedure that estimates, for each diffuse LiDAR pixel, its footprint (effective support region) and relative spatial sensitivity in a co-located RGB image plane. Using a scanned retroreflective patch with background subtraction, we recover per-pixel response maps that provide an explicit LiDAR-to-RGB correspondence for cross-modal alignment and fusion. We demonstrate the method on the ams OSRAM TMF8828.
