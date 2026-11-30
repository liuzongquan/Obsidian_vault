---
title: "EverybodyDance: Music-Driven Video Generation for Diverse Characters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.11720"
tags: ["EverybodyDance", "音乐驱动", "舞蹈生成"]
---

# EverybodyDance: Music-Driven Video Generation for Diverse Characters

提出通过2D关键点接口连接音乐与视频生成的框架EverybodyDance，可为动漫角色与拟人动物生成舞蹈视频。

[阅读原文](https://arxiv.org/abs/2512.11720)

## 内容

arXiv:2512.11720v2 Announce Type: replace
Abstract: Generating a dance video from music and a single reference image requires natural, music-responsive dancing and coherent appearance over time. Extending this beyond realistic humans is difficult because paired music--dance videos of stylized characters are scarce. We present \textbf{EverybodyDance}, a modular framework that connects music-conditioned keypoint-sequence generation with a pretrained pose-conditioned video generation model through an explicit 2D keypoint interface. Because 2D keypoints decouple body pose from visual texture and rendering style, the first stage can learn music--dance relationships solely from in-the-wild real-human videos, while the video generation model renders diverse characters and accommodates moderate differences in body proportions. To generate reliable keypoint sequences, we encode each coordinate along a spatial-bin axis and stack the encodings over time, turning keypoint-sequence generation into music-conditioned trajectory-image synthesis, analogous to text-to-image generation. A trajectory-image VAE trained from scratch classifies each coordinate over spatial bins plus a null class, recovering both locations and missing landmarks. A flow Transformer generates its latents, conditioned on music tokens that share temporal indices with the trajectory and on the separately encoded reference pose. On references spanning realistic humans, anime characters, and anthropomorphic animals, EverybodyDance achieves higher video-level scores and user preference than X-Dancer, MusicInfuser, and Wan-Dancer, including X-Dancer paired with the same pose-conditioned video generation model. See https://hot-dance.github.io/ for our generated dance videos of diverse characters.
