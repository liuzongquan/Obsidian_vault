---
title: "Dual-Stream Event-to-Video Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28656"
tags: ["EvDualDiff", "事件相机", "视频重建"]
---

# Dual-Stream Event-to-Video Reconstruction

提出双流事件到视频扩散重建，结合亮度参考与运动事件，优于现有重建方法。

[阅读原文](https://arxiv.org/abs/2611.28656)

## 内容

arXiv:2611.28656v1 Announce Type: new
Abstract: Event cameras capture brightness changes with high temporal resolution and dynamic range, but converting event streams into videos remains fundamentally ill-posed due to the lack of absolute intensity information. Resolving this ambiguity calls for a brightness reference that complements the intensity changes recorded by events. Inspired by the complementary spatial and temporal processing of the parvocellular and magnocellular pathways in human vision, we propose EvDualDiff, a dual-stream framework that combines a brightness reference from temporal-mapping events with motion-event cues for video reconstruction. Conditioned on both streams, our video diffusion model autoregressively reconstructs long sequences from a single temporal map. Photometric constraints and finetuning on self-generated rollouts reduce accumulated drift. At the hardware level, our approach requires only a minimal light-modulation mechanism on the lens of an event camera. We build this setup and collect a dataset comprising temporal-mapping events, motion events and synchronised ground-truth RGB frames. Experiments on a public benchmark and on our collected EvDual dataset demonstrate that EvDualDiff outperforms existing event-to-video reconstruction methods in fidelity, perceptual quality and video-level realism. The code and dataset will be released.
