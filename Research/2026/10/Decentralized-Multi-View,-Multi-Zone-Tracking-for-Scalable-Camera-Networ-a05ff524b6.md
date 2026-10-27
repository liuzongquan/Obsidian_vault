---
title: "Decentralized Multi-View, Multi-Zone Tracking for Scalable Camera Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33069"
tags: ["多视角跟踪", "去中心化", "BEV融合"]
---

# Decentralized Multi-View, Multi-Zone Tracking for Scalable Camera Networks

提出面向大规模相机网络的去中心化多视角跟踪系统，按动态空间分区并由轨迹统一层以锁协议与全局归并维持跨区ID一致性。

[阅读原文](https://arxiv.org/abs/2610.33069)

## 内容

arXiv:2610.33069v1 Announce Type: new
Abstract: We present a decentralized multi-view tracking system for scalable camera networks. Single-view detections are projected to bird's-eye-view (BEV) coordinates and fused by independent multi-view trackers, each managing a dynamic spatial zone. To support scalability across spatially partitioned camera networks, we introduce a decentralized layer for trajectory unification, utilizing a locking protocol and periodic track-merging operations termed global collate. This process is supported by a delayed-output buffering mechanism that retroactively applies history corrections. The configurable delay window absorbs asynchronous coordination latency and helps stabilize cross-zone identity consistency. We detail the design of dynamic zone polygons, consensus-based coordination, and the validation framework, which together maintain global ID consistency with minimal accuracy loss compared to a single-instance baseline in the evaluated configurations.
