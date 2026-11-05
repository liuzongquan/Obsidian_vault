---
title: "FlashRelight: Portrait Video Relighting with Dynamic Lighting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06355"
tags: ["FlashRelight", "人像视频重打光", "动态光照"]
---

# FlashRelight: Portrait Video Relighting with Dynamic Lighting

提出两阶段框架FlashRelight，支持环境贴图、文本与参考视频三种控制方式实现人像视频动态重打光。

[阅读原文](https://arxiv.org/abs/2611.06355)

## 内容

arXiv:2611.06355v1 Announce Type: new
Abstract: Portrait video relighting aims to modify the illumination of a portrait video while preserving photorealism and temporal stability. The task becomes particularly challenging under dynamic lighting, where illumination direction, intensity, and color vary over time. To tackle this problem, we introduce FlashRelight, a novel two-stage framework for dynamic portrait video relighting. FlashRelight first suppresses the source illumination through delighting, and then synthesizes the target dynamic lighting on an illumination-neutral portrait video. FlashRelight supports three complementary control modalities: envmap sequences for explicit frame-level lighting control, dynamic lighting text for semantic illumination editing, and lighting reference videos for visual lighting transfer. Training follows a low-cost hybrid strategy that combines static one-light-at-a-time (OLAT) data with generated dynamic-lighting portrait videos, covering both controlled illumination variation and realistic portrait motion. Extensive experiments show that FlashRelight achieves temporally coherent and photorealistic dynamic relighting while enabling flexible cross-video lighting transfer. Code is available at https://github.com/vivoCameraResearch/FlashRelight
