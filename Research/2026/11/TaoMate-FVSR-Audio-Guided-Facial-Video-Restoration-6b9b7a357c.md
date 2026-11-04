---
title: "TaoMate-FVSR: Audio-Guided Facial Video Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03393"
tags: ["TaoMate-FVSR", "口型同步", "人脸视频修复"]
---

# TaoMate-FVSR: Audio-Guided Facial Video Restoration

提出音频引导的人脸视频修复框架，基于视频扩散Transformer重建嘴部细节并对齐口型，LPIPS与口型同步指标最优。

[阅读原文](https://arxiv.org/abs/2611.03393)

## 内容

arXiv:2611.03393v2 Announce Type: replace
Abstract: Low-quality facial videos suffer from missing fine details, while AI-generated videos may additionally contain implausible teeth and lip movements that do not match the speech. Restoring the mouth region is particularly challenging: enhancing existing details can preserve structural errors, whereas regenerating them risks changing facial identity and articulation. We propose an audio-guided facial video restoration framework that reconstructs unreliable mouth details and aligns lip movements with the speech while preserving facial identity and temporal consistency. Built on a video diffusion transformer, our framework mixes input video latents with noise to retain useful source information while allowing corrupted details to be regenerated. Audio guides lip movements, reference images constrain facial appearance, and previously generated frames promote temporal consistency. We train the model in two stages, first learning visual restoration from degraded images and videos, then learning audio-guided lip correction from degraded dubbed videos. The resulting model supports both restoration with the original audio and visual dubbing with replacement audio. On talking-head restoration benchmarks, our method achieves the lowest LPIPS and DISTS and the best lip synchronization scores among the evaluated restoration baselines. Qualitative results on AI-generated videos further show improvements in facial detail and mouth-region appearance, including clearer tooth boundaries and lip contours.
