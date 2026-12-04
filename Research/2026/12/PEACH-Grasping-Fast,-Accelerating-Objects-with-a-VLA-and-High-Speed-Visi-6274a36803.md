---
title: "PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05027"
tags: ["PEACH", "高速视觉", "VLA抓取"]
---

# PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision

提出PEACH用高速视觉编码运动状态并配合约100Hz异步流匹配动作专家，传送带抓取恒速下成功率86.9%，最强基线仅15.0%。

[阅读原文](https://arxiv.org/abs/2612.05027)

## 内容

arXiv:2612.05027v1 Announce Type: cross
Abstract: Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerates larger errors than grasping. Prior work reduces or compensates for inference latency; we hypothesize that perception remains the bottleneck: (H1) explicitly estimating the object's motion, which most VLAs and world action models (WAMs) lack, lets a policy match it despite latency, and (H2) high-rate observations fed directly to action generation keep this estimate fresh for fast, accelerating objects. Here, we propose PEACH: Perception-Enhanced Agile Control of VLAs with High-Speed Vision. It augments a pretrained VLA with a lightweight fast module that reads high-speed vision at hundreds of fps and encodes the object's motion state into a motion feature, and with an asynchronous flow-matching action expert that updates action chunks at about 100 Hz. In preliminary simulation experiments on conveyor grasping at 0.1-1.8 m/s and up to 2.5 m/s$^2$, PEACH outperforms all eight VLA and WAM baselines in every condition and at every speed, reaching 86.9% at constant speed versus 15.0% for the strongest baseline. Removing the motion feature reduces success to 11.7% (H1), and under acceleration, success falls from 88-89% at 250-500 fps to 72-74% at 50-100 fps (H2). We further plan to validate PEACH with a real robot arm and conveyor.
