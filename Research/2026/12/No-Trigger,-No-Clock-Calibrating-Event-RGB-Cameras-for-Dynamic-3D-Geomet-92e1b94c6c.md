---
title: "No Trigger, No Clock: Calibrating Event-RGB Cameras for Dynamic 3D Geometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41686"
tags: ["EvSync4D", "事件相机", "动态3D"]
---

# No Trigger, No Clock: Calibrating Event-RGB Cameras for Dynamic 3D Geometry

提出EvSync4D，无需共享触发或时钟校准事件-RGB相机，并用事件约束动态物体几何。

[阅读原文](https://arxiv.org/abs/2611.41686)

## 内容

arXiv:2611.41686v1 Announce Type: new
Abstract: An event camera at a second viewpoint can constrain the depth of moving objects, but exploiting independently recorded event and RGB streams is difficult: the temporal offset is unknown, the pair is uncalibrated, and events have no direct counterpart in RGB images. We present EvSync4D, a framework that calibrates such a pair from an ordinary moving checkerboard, without a shared trigger or clock, and uses calibrated events to refine the metric geometry of moving objects. We first recover the recording offset by correlating cross-modal motion and refine it to sub-frame precision jointly with the epipolar geometry. Board poses from the RGB view then predict the moving grid, and aligning raw events with its projected lines jointly estimates the event-camera intrinsics and distortion, the metric extrinsics, and a residual offset, with no corner detection in the event view, intensity reconstruction, or task-specific training. On the calibrated static rig, sparse event correspondences correct the scale and local errors of a monocular depth prior, while pretrained RGB tracks, event-view consistency, and local shape preservation regularize moving-object geometry over time. Experiments on synthetic and real data demonstrate higher calibration accuracy and improved depth estimation accuracy for moving objects.
