---
title: "The Spindle Lidar Codec: Point Cloud Compression for Spinning Lidars"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37689"
tags: ["Spindle", "激光雷达压缩", "距离图"]
---

# The Spindle Lidar Codec: Point Cloud Compression for Spinning Lidars

提出Spindle旋转激光雷达点云编解码器，按光束与发射时间展开距离图并保持点序。

[阅读原文](https://arxiv.org/abs/2611.37689)

## 内容

arXiv:2611.37689v1 Announce Type: new
Abstract: Autonomous vehicles record vast amounts of lidar data, yet many public driving datasets store their point clouds with little or no compression. Most existing codecs reorder the points, drop some of them or give no bound on the error of a single point, which breaks downstream tasks that rely on the original structure. We therefore define requirements for a general-purpose lidar codec, which keeps every point with its auxiliary channels in its order within a fixed error and decodes in real time. Given these requirements, we find that coding agents identify the structure of the sensor and need less than half the bits of the best published codec that codes all channels, at a token cost of as little as 5 US dollars. Based on their codecs, we propose Spindle, a rule-based codec built on the working principle of a spinning lidar. Each beam fires at a fixed elevation while the sensor rotates, so a sweep can be unrolled into a range image whose rows are the beams and whose columns are the firing times. With a short description of the sensor, only the range and two small angle corrections remain to be coded per point. On nuScenes, Spindle compresses lidar data about 30 times and needs 20 percent fewer geometry bits than the most compact published codec. Against G-PCC, the fastest codec of similar size that keeps the bound, it needs 33 percent fewer bits and decodes over ten times faster, and a slower learned variant saves a further 11 percent. Segmentation and detection networks keep 99 percent of their accuracy without retraining. Code for ten datasets will be released.
