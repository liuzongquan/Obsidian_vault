---
title: "CROSS-Calib: Selective Channel Calibration for Ultrasound Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31684"
tags: ["CROSS-Calib", "超声重建", "通道校准"]
---

# CROSS-Calib: Selective Channel Calibration for Ultrasound Reconstruction

CROSS-Calib用跨通道参考校准超声信号，在增益误差和瞬态干扰下优于基线。

[阅读原文](https://arxiv.org/abs/2611.31684)

## 内容

arXiv:2611.31684v1 Announce Type: new
Abstract: Ultrasound imaging provides views of internal tissue in real time for medical diagnosis. However, ultrasound signals may be affected by interference, and correcting errors and removing transient interference while preserving valid echoes remains challenging. We propose CROSS-Calib, a channel recovery method that uses predictions from other channels as references for amplitude and phase calibration, while a gate using context selectively combines calibrated measurements with predicted echoes to retain usable samples and repair unreliable ones. On the in vivo test set, CROSS-Calib outperforms all baseline models under gain errors and transient interference, while phantom tests show that the model restores cyst contrast with echo widths of wire targets close to the clean reference. CROSS-Calib can perform channel calibration and selective repair before beamforming to improve echo usability and image quality.
