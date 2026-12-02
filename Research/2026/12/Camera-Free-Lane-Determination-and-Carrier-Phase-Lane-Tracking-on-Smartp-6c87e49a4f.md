---
title: "Camera-Free Lane Determination and Carrier-Phase Lane Tracking on Smartphones"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00987"
tags: ["车道判定", "载波相位", "智能手机定位"]
---

# Camera-Free Lane Determination and Carrier-Phase Lane Tracking on Smartphones

构建无摄像头的智能手机车道判定公开基准，提出引擎无关车道滤波与载波相位车道跟踪，减少误判车道区间31%至71%。

[阅读原文](https://arxiv.org/abs/2612.00987)

## 内容

arXiv:2612.00987v1 Announce Type: new
Abstract: Showing a driver which lane they are in, without a camera, requires deciding the lane from smartphone positioning alone. Published results are promising but rest on private data, incompatible definitions and a single positioning engine each. We make four contributions. (i) The first public, reproducible benchmark for camera-free lane determination, to our knowledge: lane ground truth for the Google Smartphone Decimeter Challenge data (47 freeway drives, 791 km), three real-time positioning engines and three lane-map tiers under one metric. (ii) An engine-agnostic lane filter that cuts wrong-lane episodes by 31% to 71% and lifts a base-station engine to 98.8% on the most confident half of epochs. (iii) A lane tracker driven by time-differenced carrier phase, which needs no base station: it measures lateral displacement over 10 s to 0.11 m at the 95th percentile, follows the lane from a known position for minutes while phase lock lasts, and in the 5 s after a lane change is correct 64% of the time against the filter's 39% (83% against 69% with a base station). (iv) An explanation of what remains: without a base station the slow position bias is half a lane wide and shared by phones in the same car, so the lane index is ambiguous by an integer that neither layer resolves; accuracy stays near 70%, and a lane fix supplied once holds for two to five minutes. Every hypothesis was pre-registered and tested once on frozen code, and the two main effects recur on held-out drives from a different data release. Code, protocols and pre-registrations are public.
