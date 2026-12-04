---
title: "Kinematic Hypothesis Context: Embodiment-Conditioned Learned Video Coding for Bandwidth-Limited Robot Policy Uplinks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07411"
tags: ["KHC", "学习式视频编码", "机器人上行"]
---

# Kinematic Hypothesis Context: Embodiment-Conditioned Learned Video Coding for Bandwidth-Limited Robot Policy Uplinks

KHC利用关节状态与相机标定生成运动假设，引导学习式编解码器降低机器人上行图像码率。

[阅读原文](https://arxiv.org/abs/2611.07411)

## 内容

arXiv:2611.07411v2 Announce Type: replace-cross
Abstract: A robot sends camera observations to a remote policy while also reporting the motion that produced them. We use the latter signal to reduce the cost of the former. Kinematic Hypothesis Context (KHC) lets both endpoints warp a decoded reference using joint states, link geometry and camera calibration. A learned codec fuses the hypotheses with image history; the geometry requires no separate image side stream, and transmitted joints count toward the uplink budget. Across nine measured rate points (0.0124 to 0.1261 pooled bits/pixel), the deployed model KHC-LR saves 27.6 percent in PSNR BD-rate and 29.7 percent at equal policy action deviation over a matched history codec. At equal action deviation, it saves 52.4 percent over x264, 56.2 percent over SVT-AV1, 30.1 percent over DCVC-RT, and 5.1 percent over VTM-23 (12.0 percent in the narrowband range). Across 48,000 manipulation rollouts with two frozen policies, matching both codecs at 128 by 128 yields gains of 30.13 and 26.00 percentage points at 4 and 6 kbps budgets; with the flow-matching policy pi0.5 the gain is 5.50 points at a measured 12.59 kbps. A batched implementation halves dual-camera transmit latency in a matched profile. Real-robot transfer and delay-aware control identify two separate deployment requirements: informative calibration motion and query turnaround that fits the action horizon.
