---
title: "When Reconstruction Helps Event-Camera Person Triggers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13488"
tags: ["事件相机", "E2VID", "行人检测"]
---

# When Reconstruction Helps Event-Camera Person Triggers

在192个真实事件相机窗口上比较编码与重建方案，E2VID重建在受控输入历史下人检测收益最高。

[阅读原文](https://arxiv.org/abs/2611.13488)

## 内容

arXiv:2611.13488v1 Announce Type: new
Abstract: Event cameras record asynchronous changes in brightness. To use a general visual model as a recording trigger, a system must represent these measurements in a form the model can interpret. We compare direct grayscale accumulation, two temporal encodings, and two intensity reconstructors on paired real event data. On 192 windows from four held-out DSEC recordings, thresholds calibrated only on development data yielded 40 of 52 person detections and 12 of 140 background positives with E2VID. The strongest direct temporal encoding at an admissible fixed cutoff yielded 14 detections and seven background positives. A retrospective comparison at a common 10% background-positive cap yielded 40 detections for E2VID and at most 19 for any direct encoding. FireNet+ had lower preparation cost and produced 21 detections with zero observed background positives at its frozen cutoff. On the same 192 windows, Qwen3-VL-4B yielded 33/52, 2/140 with E2VID and 9/52, 9/140 with the highest-recall direct rendering, the three-bin image (person detections, background positives). A 96-second exploratory replay illustrates the sensitivity of episode capture and recording starts to cutoff selection. The experiments identify a detection benefit from reconstruction under controlled input history and distinguish it from the cost and false starts of continuous triggering.
