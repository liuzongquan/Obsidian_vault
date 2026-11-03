---
title: "TaoMate-HD: Progressive-Resolution Autoregressive Audio-Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03394"
tags: ["TaoMate-HD", "音视频生成", "自回归"]
---

# TaoMate-HD: Progressive-Resolution Autoregressive Audio-Video Generation

TaoMate-HD分块渐进分辨率自回归生成音视频，较直接高分辨率生成提速1.6倍并支持小时级输出。

[阅读原文](https://arxiv.org/abs/2611.03394)

## 内容

arXiv:2611.03394v1 Announce Type: new
Abstract: Streaming digital humans produce detailed video while continuing speech as new text arrives. High-resolution denoising is costly, and text updates can cause repeated or interrupted speech. We present TaoMate-HD, an autoregressive model for high-resolution audio-video streaming. For each short segment, or chunk, two denoising steps establish coarse video structure at low resolution. A final step refines the video to high resolution, with audio generated throughout the same trajectory. Each stage passes its audiovisual predictions to the same stage of the next chunk as history. Across text updates, the model retains this history to infer what has already been spoken. Continuation training utilizes asymmetric text conditioning, with separate text windows for generation and distillation. Experiments show a 1.6x speedup over direct high-resolution generation with the same model and hardware. Optimized stage-parallel deployment provides a further 1.9x overall speedup over serial progressive generation. Our continuation training reduces character error rate by 11.18 percentage points relative to the baseline. The model also supports hour-long audiovisual generation. Our project page is https://taoliveaigc.github.io/TaoMate-HD.
