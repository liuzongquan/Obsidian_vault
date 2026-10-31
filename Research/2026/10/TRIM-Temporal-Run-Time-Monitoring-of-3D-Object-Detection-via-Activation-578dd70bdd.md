---
title: "TRIM: Temporal Run-Time Monitoring of 3D Object Detection via Activation Statistics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38613"
tags: ["TRIM", "3D检测监控", "时序监控"]
---

# TRIM: Temporal Run-Time Monitoring of 3D Object Detection via Activation Statistics

提出利用激活统计的时序运行时监控TRIM以检测3D目标漏检，NuScenes上AUROC由0.686升至0.704。

[阅读原文](https://arxiv.org/abs/2610.38613)

## 内容

arXiv:2610.38613v1 Announce Type: new
Abstract: Reliable perception is essential to intelligent transportation systems, yet deep neural networks can silently miss safety-critical objects while continuing to produce apparently plausible outputs. Existing run-time monitors for 3D object detection generally assess each frame independently and therefore cannot exploit the temporal evolution of occlusion, point sparsity, and scene complexity. We present TRIM, a lightweight temporal monitor that detects missed-object failures without modifying or retraining the underlying detector. TRIM summarises intermediate activations using compact channel-wise statistics and processes short sequences of these summaries with a temporal convolutional network. Experiments on NuScenes show that temporal monitoring improves AUROC from 0.686 to 0.704 and reduces the false alarm rate at 95% recall from 0.818 to 0.759 compared with single-frame monitoring. Early and intermediate backbone features provide the strongest monitoring signal, while the temporal inference head requires only 0.159 ms on a CPU.
