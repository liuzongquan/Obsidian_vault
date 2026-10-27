---
title: "WeVisOne-VL: Unified Visual Perception from Objects to Pixels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31329"
tags: ["WeVisOne-VL", "像素级感知", "微信视觉"]
---

# WeVisOne-VL: Unified Visual Perception from Objects to Pixels

微信提出WeVisOne-VL，通过特殊Token接入轻量像素解码器统一检测、定位、计数、OCR、分割与抠图，30余基准领先。

[阅读原文](https://arxiv.org/abs/2610.31329)

## 内容

arXiv:2610.31329v2 Announce Type: replace
Abstract: Existing vision-language models (VLMs) remain unreliable for fine-grained visual perception. In this report, we present WeVisOne-VL (WeChat Vision All-in-One), a powerful VLM that unifies object-level and pixel-level perception through structured next-token prediction. It supports multiple visual tasks including object detection, referring localization, counting, OCR, segmentation, and matting, enabling localization at any user-specific granularity, from points and boxes to masks and alpha mattes. Architecturally, we integrate a lightweight pixel decoder into the VLM via a special token to generate instance-level pixel outputs. We train the model with a three-stage curriculum SFT followed by mixed-task RL. Across over 30 benchmarks, WeVisOne-VL demonstrates leading performance on both object-level and pixel-level tasks, while maintaining robust rejection for object-absent queries. By releasing WeVisOne-VL to the open-source community, we hope to advance VLMs from broad visual understanding toward truly reliable perception systems for real-world deployment.
