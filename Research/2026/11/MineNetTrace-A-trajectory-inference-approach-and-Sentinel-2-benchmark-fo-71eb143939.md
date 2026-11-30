---
title: "MineNetTrace: A trajectory inference approach and Sentinel-2 benchmark for global mine monitoring"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37858"
tags: ["TRACE-Net", "矿山监测", "变化检测"]
---

# MineNetTrace: A trajectory inference approach and Sentinel-2 benchmark for global mine monitoring

提出TRACE-Net轨迹推断方法并发布MineNetTrace全球矿山监测基准，提升时序变化一致性。

[阅读原文](https://arxiv.org/abs/2611.37858)

## 内容

arXiv:2611.37858v1 Announce Type: new
Abstract: Remote mine monitoring requires consistent and accurate mapping of mine extent from long time series of satellite images. This is difficult for conventional bitemporal change detection, which compares two images at a time. Here, we introduce TRACE-Net, a change detection approach that considers the full time-series trajectory of each pixel to infer when it was mined or converted to mine-related infrastructure. We demonstrate TRACE-Net on MineNetTrace, a new global benchmark dataset of 25 mines with 205 Sentinel-2 acquisitions, six-class masks of the first and last acquisition of each mine and harmonised mine production records. For eight test mines, the trajectory inference makes the maps temporally consistent without lowering the accuracy at the annotated dates: one-year false changes fall nearly fourteenfold and the pixel flip rate falls from 3.1% to 0.6%. The mapped one-year change is close to the ground truth. The same inference also raises the change accuracy and lowers the flip rate of other published semantic change detection architectures without retraining. On the EuroMineNet benchmark, TRACE-Net doubles the one-year change F1, and two masks per site train a network about as accurate as ten annual masks do. The mapped area increments are consistent with reported production across mines. This supports deriving annual maps of mine components with networks trained on sites annotated at only two dates.
