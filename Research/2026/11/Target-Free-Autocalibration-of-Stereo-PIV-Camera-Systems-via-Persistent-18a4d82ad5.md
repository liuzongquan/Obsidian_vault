---
title: "Target-Free Autocalibration of Stereo PIV Camera Systems via Persistent-State Motion Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18741"
tags: ["立体PIV", "自标定", "CUT3R"]
---

# Target-Free Autocalibration of Stereo PIV Camera Systems via Persistent-State Motion Representations

提出无需标定板的立体PIV自标定方法，通过粒子运动而非外观匹配回归跨视角对应并恢复相对位姿。

[阅读原文](https://arxiv.org/abs/2611.18741)

## 内容

arXiv:2611.18741v1 Announce Type: new
Abstract: Stereo Particle Image Velocimetry (PIV) recovers three-component velocity fields by triangulating tracer particles observed by synchronized cameras. It requires an accurate extrinsic calibration, which is still obtained by inserting a physical target into the flow and must be repeated whenever the rig is moved. We present a target-free method that calibrates a stereo PIV rig directly from particle image sequences. Because tracer particles are visually indistinguishable, we match motion rather than appearance: building on CUT3R, each camera stream is processed by a recurrent transformer whose persistent state accumulates particle motion over time. The state is decoded into per-camera optical flow and queried by a cross-view decoder that regresses bidirectional point correspondences, from which the relative pose is recovered with a five-point RANSAC solver. We train on a new synthetic stereo PIV dataset with ground-truth poses and evaluate on standard PIV optical flow benchmarks and on 200 real rig placements. Our model achieves lower flow error than existing PIV networks, more accurate cross-view correspondences than COTR, and higher pose accuracy than the strongest detector-matcher pipelines on both synthetic and real data, without any calibration target.
