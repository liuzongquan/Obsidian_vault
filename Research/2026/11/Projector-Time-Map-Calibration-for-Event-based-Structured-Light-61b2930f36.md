---
title: "Projector Time Map Calibration for Event-based Structured Light"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27412"
tags: ["事件相机", "结构光", "自标定"]
---

# Projector Time Map Calibration for Event-based Structured Light

指出事件式结构光的平行扫描与独立时间戳假设不成立，改用时间码直接识别投影像素，并通过数秒时空自标定恢复系统几何。

[阅读原文](https://arxiv.org/abs/2611.27412)

## 内容

arXiv:2611.27412v1 Announce Type: new
Abstract: Existing event-based structured light obtains a dense projector-camera correspondence from the timestamp of an event. It assumes that the projector scans a parallel raster and that the sensor timestamps each pixel independently, and we show that neither assumption holds. We obtain the correspondence from a temporal code that identifies the projector pixel directly and therefore needs no prior calibration, we calibrate the projector time map from the same recording, and we recover the geometry of the system and the offsets between its clocks by a spatio-temporal self-calibration in a preamble of a few seconds that needs no reference object and no second camera.
