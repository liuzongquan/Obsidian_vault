---
title: "KV-SLAM: Real-Time SLAM via Flexible KV Caching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00050"
tags: ["KV-SLAM", "实时建图", "KV缓存"]
---

# KV-SLAM: Real-Time SLAM via Flexible KV Caching

提出基于灵活KV缓存的实时单目稠密SLAM，用局部缓存与全局关键帧图控制增长，7-Scenes上约35FPS。

[阅读原文](https://arxiv.org/abs/2612.00050)

## 内容

arXiv:2612.00050v1 Announce Type: new
Abstract: We present KV-SLAM, a real-time monocular dense SLAM system built around flexible key-value (KV) caching with an off-the-shelf geometry model. A bounded local cache supports frame-level tracking, while a persistent global keyframe map retains a longer history. When the cache lacks sufficient geometric support, KV-SLAM selects views from the global map. It rebuilds the cache from these views if they suffice. Otherwise, it adds the current frame as a keyframe and builds the cache from both. This design enables continued localisation in mapped regions while controlling keyframe growth. KV-SLAM achieves state-of-the-art performance across indoor and outdoor benchmarks and runs at approximately 35 FPS end-to-end on 7-Scenes using a single consumer GPU.
