---
title: "Kandinsky 6.0 Video: Foundation Models for Synchronized Video and Audio Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.05608"
tags: ["Kandinsky 6.0", "音视频同步", "CrossDiT"]
---

# Kandinsky 6.0 Video: Foundation Models for Synchronized Video and Audio Generation

发布3B与29B音视频同步生成模型，5秒视频配44kHz音频，MIT许可开源权重与代码。

[阅读原文](https://arxiv.org/abs/2610.05608)

## 内容

arXiv:2610.05608v2 Announce Type: replace-cross
Abstract: We present Kandinsky 6.0 Video, a family of foundation diffusion models for synchronized text-to-audio-video generation, comprising Kandinsky 6.0 Video Lite (3B parameters) and Kandinsky 6.0 Video Pro (29B parameters). Both models generate 5-second video clips with synchronized 44 kHz audio, including lip-sync, in text-to-audio-video (T2AV) and image-to-audio-video (I2AV) modes; a built-in super-resolution model raises the output resolution to Full-HD (1920x1080). Building on the video generation capabilities of Kandinsky 5.0, Kandinsky 6.0 Video employs a dual-stream CrossDiT architecture that connects a pretrained video stream and a newly trained audio stream through bidirectional cross-attention for temporal and semantic alignment. Our continuous pretraining strategy first trains the audio stream from scratch on large-scale audio corpora and then trains both streams jointly on paired audio-video data while preserving unimodal fidelity; pretraining is followed by supervised fine-tuning, reinforcement-learning-based post-training, and distillation. In side-by-side human evaluation, Kandinsky 6.0 Video Pro clearly outperforms its predecessor, Kandinsky 5.0 Video Pro, and remains competitive with leading audio-video generation models, outperforming LTX 2.5 and Seedance 2.0 in speech quality. To accelerate open research and deployment in multimedia generation, we release the code, model checkpoints, and diffusers integration under the MIT license.
