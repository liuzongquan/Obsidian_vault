---
title: "RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00920"
tags: ["RETAIN", "视觉查询定位", "Ego4D"]
---

# RETAIN: Online Visual Query Localisation with Bounded Object-Level Memory

提出RETAIN在线视觉查询定位，用有界对象级记忆，查询快10-44倍。

[阅读原文](https://arxiv.org/abs/2612.00920)

## 内容

arXiv:2612.00920v1 Announce Type: cross
Abstract: With the growing adoption of smart glasses, wearable cameras and embodied agents such as autonomous robots, an increasing amount of egocentric video is becoming available, powering applications such as lost-object retrieval, personalised assistance and robot navigation. Many of these applications rely on visual query localisation (VQL), which involves localising the most recent occurrence of a given object in previously observed video. However, existing VQL methods mostly operate offline, storing the entire recording and searching it for every query, which causes storage and latency to grow with the video length and makes their deployment on edge devices impractical. To address this, we propose RETAIN, an online, memory-based VQL framework that condenses the video stream into a bounded object-level memory containing a fixed number of slots. As the video streams, each object either updates its existing slot or occupies a new one, thereby maintaining the track of its latest occurrence. At inference time, queries are answered solely from these slots using lightweight learned components, without revisiting the video. On the Ego4D VQ2D benchmark, RETAIN achieves relative gains of 30% in temporal AP25 and 5% in spatio-temporal AP25 over the best offline method, while keeping its storage fixed regardless of video length and answering queries 10-44x faster on average. Our code is available at https://github.com/SparshRastogi/RETAIN alongside an interactive demo at https://sparshrastogi.github.io/RETAIN.
