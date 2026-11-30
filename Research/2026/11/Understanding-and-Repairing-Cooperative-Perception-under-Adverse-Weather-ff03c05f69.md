---
title: "Understanding and Repairing Cooperative Perception under Adverse Weather"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35110"
tags: ["协同感知", "恶劣天气", "LiDAR"]
---

# Understanding and Repairing Cooperative Perception under Adverse Weather

揭示天气诱导上下文干扰机制，并提出AWCR重排序与校正方法提升恶劣天气下协同检测AP。

[阅读原文](https://arxiv.org/abs/2610.35110)

## 内容

arXiv:2610.35110v3 Announce Type: replace
Abstract: A cooperative detector can miss a vehicle that it detected in the original scan, even though only the surrounding LiDAR returns have changed. Such misses occur in all 16 V2X-R test scenes in both simulated fog and snow. Based on these observations, we remove exterior points from CoInfra scans and hold the altered inputs fixed. Restoring V2X-ViT's pre-change features around all annotated objects just before fusion recovers 71/72 induced misses. Each of three equal-area exterior restorations recovers 0/72. We trace these misses to changes in pre-fusion object-neighborhood representations, a mechanism we call Weather-Induced Context Interference. Across V2X-R scenes combined, changes confined to vehicle boxes cause more misses than exterior changes alone in fog. In snow, exterior changes cause more misses. Without pre-change features at inference, we examine the current candidates. Some missed targets retain an accurate box, while others have none that meets the overlap threshold. Adverse-Weather Cooperative Repair (AWCR) generates bounded alternatives to the original boxes. Original and corrected boxes compete for the same shortlist. AWCR jointly ranks the admitted boxes using current receiver and peer measurements. Across three fits, AWCR raises V2X-ViT's car BEV AP@0.7 by 4.22 points on CoInfra adverse-weather development recordings and by 3.71 on a held-out heavy-snow recording. On natural adverse-weather inputs, reranking recovers overlooked accurate boxes, and local correction recovers some targets whose best original box narrowly misses the overlap threshold.
