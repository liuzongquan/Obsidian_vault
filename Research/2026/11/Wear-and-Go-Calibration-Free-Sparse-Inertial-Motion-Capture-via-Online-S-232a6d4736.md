---
title: "Wear and Go: Calibration Free Sparse Inertial Motion Capture via Online Sensor Setup Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22894"
tags: ["MOSAIC", "惯性动捕", "免校准"]
---

# Wear and Go: Calibration Free Sparse Inertial Motion Capture via Online Sensor Setup Estimation

论文提出MOSAIC，无需校准姿势即可从普通运动估计稀疏惯性传感器配置，并在真实记录上验证。

[阅读原文](https://arxiv.org/abs/2611.22894)

## 内容

arXiv:2611.22894v1 Announce Type: new
Abstract: Sparse inertial motion capture typically assumes that each sensor's anatomical identity and mounting orientation are known. We present MOSAIC (Motion-based Sensor Assignment and Inertial Calibration), a framework that recovers this setup from ordinary motion without a calibration pose. Our central insight is that body pose changes continuously while the sensor setup persists, allowing movements that are individually ambiguous to provide complementary evidence over time. A setup network processes unordered sensor streams with temporal and cross-sensor attention, then accumulates assignment and rotation evidence into a session-level estimate. The recovered setup canonicalizes measurements for frozen pretrained pose estimators, separating sensor configuration from motion reconstruction. For sensors worn at prescribed body sites, evaluation on real inertial recordings with randomized setups shows near-calibrated pose accuracy for bounded offsets and substantial benefits from accumulation under arbitrary orientations. Transfer across pose networks supports setup recovery as a reusable interface between interchangeable sensors and pretrained pose models.
