---
title: "FGSCalib: Targetless Camera-LiDAR Extrinsic Calibration from Foreground Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30935"
tags: ["FGSCalib", "相机-LiDAR", "无靶标标定"]
---

# FGSCalib: Targetless Camera-LiDAR Extrinsic Calibration from Foreground Segmentation

提出FGSCalib利用前景分割做无靶标相机-LiDAR标定，真实数据中位误差9.5厘米、0.9度。

[阅读原文](https://arxiv.org/abs/2611.30935)

## 内容

arXiv:2611.30935v1 Announce Type: new
Abstract: Camera-LiDAR pairs installed as fixed infrastructure need periodic recalibration, but a calibration target takes the installation out of service. We present FGSCalib, a targetless method that calibrates a stationary camera-LiDAR pair from the objects moving in its view. We only assume that arbitrary moving objects are present in the scene: each sensor separates the moving foreground from the static background, without relying on object classes. With the correct extrinsic, the LiDAR foreground points project onto the camera foreground. FGSCalib turns the camera mask into a boundary-proximity field and finds the extrinsic by two-stage simulated annealing over selected frame pairs. It needs no measured initial extrinsic (random starts give similar results) and works with both rotating and non-repetitive LiDARs. We evaluate it on 21 simulated scenarios with exact ground truth and on 72 real ones (nine camera-LiDAR pairs in eight scenes), with a reference averaged from 43 manual calibrations. In simulation the median error is 5.3 cm and 0.19{\deg}. On real data we use a tolerance of 18 cm and 1.8{\deg}, met by 93% of single manual calibrations. Keeping the lowest-cost of five runs, FGSCalib meets it in 51 of the 72 scenarios: in 20 of 24 with the Livox, where the strongest of five baselines reaches 11, and in 31 of 48 with the two rotating LiDARs, where only one baseline estimate does. Its median error is 9.5 cm and 0.9{\deg}, against 7.3 cm and 0.7{\deg} for a single manual calibration. The code and the dataset are available online.
