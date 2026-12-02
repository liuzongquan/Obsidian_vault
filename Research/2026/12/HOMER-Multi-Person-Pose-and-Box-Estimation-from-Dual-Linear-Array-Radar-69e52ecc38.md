---
title: "HOMER: Multi-Person Pose and Box Estimation from Dual Linear-Array Radar in Unseen Rooms"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36809"
tags: ["HOMER", "毫米波雷达", "多人位姿估计"]
---

# HOMER: Multi-Person Pose and Box Estimation from Dual Linear-Array Radar in Unseen Rooms

提出HOMER用双线阵雷达估计多人体姿与框，未见房间中框AP达25.3。

[阅读原文](https://arxiv.org/abs/2611.36809)

## 内容

arXiv:2611.36809v2 Announce Type: replace-cross
Abstract: Millimeter-wave radar can monitor older people at home without a camera, but every home is a room the radar has not seen in training, often shared by several people. We present HOMER, which estimates the pose and bounding box of several people from two linear-array radars and is built on two properties of the measurement that hold in every room. First, the echo of one person extends at most half a body width plus one angular resolution cell from the body center and can hold several peaks; HOMER keeps one peak within this response radius and refines each detection in a search window that shrinks from layer to layer. Second, a camera label covers only the visible part of a person, whereas the radar senses the whole body; HOMER estimates the whole body in metric units, and a separate readout, trained without altering that estimate, moves the bottom edge of the box to where the visible part ends. On the P2S2 split of the MMVR dataset, whose test set includes a room absent from training, HOMER reaches 25.3 box AP in that room against 19.1 for REXO with the same four input frames, a difference of 6.2 with a 95% interval of [4.3, 7.8]. On the full split it reaches 25.1 against 23.5, and in the unseen room it reaches 16.1 keypoint AP. Code is available at https://github.com/rtb-1005/Homer.
