---
title: "BADAS-3.0: Real-Time Driving Perception and Planning from One Camera"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26294"
tags: ["BADAS-3.0", "单目驾驶", "实时感知"]
---

# BADAS-3.0: Real-Time Driving Perception and Planning from One Camera

1B参数单摄像头模型50ms内预测速度、轨迹与六条未来轨迹，跨相机平台minADE比34B模型低44%。

[阅读原文](https://arxiv.org/abs/2611.26294)

## 内容

arXiv:2611.26294v1 Announce Type: cross
Abstract: We ask how far a driving model can get with one camera and real-time latency. BADAS-3.0 is a 1B-parameter video encoder with four small heads. From two seconds of one forward camera, it predicts the current speed, the metric path just driven, a collision-risk score and six candidate futures over 6.4 seconds, in under 50 ms. Given the car's current speed, BADAS-3.0 has 44% lower minADE$\_6$ over five trajectory benchmarks than the 34B Alpamayo 2 Super, which reads six cameras and runs over 100x slower. The gain comes from camera rigs that neither model was trained on. On the rig they share, the two are on par. Existing benchmarks are mostly nominal driving, so we add two open-loop safety benchmarks, one of real dashcam collisions and near-misses and one of Euro NCAP scenarios. On both, BADAS-3.0 has a higher pass rate than every published planner we tested.
