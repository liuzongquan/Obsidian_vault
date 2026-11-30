---
title: "HOMER: Multi-Person Pose and Box Estimation from Dual Linear-Array Radar in Unseen Rooms"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36809"
tags: ["HOMER", "毫米波雷达", "多人姿态"]
---

# HOMER: Multi-Person Pose and Box Estimation from Dual Linear-Array Radar in Unseen Rooms

提出双线性阵列雷达多人姿态与包围盒估计模型HOMER，在未见房间上包围盒AP达25.3，超过REXO。

[阅读原文](https://arxiv.org/abs/2611.36809)

## 内容

arXiv:2611.36809v1 Announce Type: cross
Abstract: Radar can watch over older people at home without a camera, but every home that installs it is a room the sensor has never seen, often shared by several people. We present HOMER, a model for multi-person pose and box estimation from two linear-array millimeter-wave radars built around two facts of the measurement. A person's echo extends half a body width plus one angular resolution cell from its center, so one person can produce several peaks; we keep one peak within this response radius and let each query search a window that shrinks from layer to layer. A camera label covers only the visible part of a person, whereas the radar senses the whole body; a readout detached from the gradient moves only the bottom edge of the box to the visible extent. On the P2S2 split of MMVR, whose test set contains one room absent from training, HOMER reaches 25.3 box AP in that room against 19.1 for REXO from the same four input frames, a difference of 6.2 with a 95% interval of [4.3, 7.8], 25.1 against 23.5 on the full split, and 16.1 pose AP in the unseen room (MMVR keypoint AP with the box area as OKS scale).
