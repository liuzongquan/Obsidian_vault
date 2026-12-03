---
title: "Fast and Adaptive Visual Memory for Video and World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04174"
tags: ["CodecMem", "视频记忆", "编解码器"]
---

# Fast and Adaptive Visual Memory for Video and World Models

提出CodecMem运动补偿tubelet编解码记忆，以更低FLOPs支持长上下文视频与世界模型。

[阅读原文](https://arxiv.org/abs/2612.04174)

## 内容

arXiv:2612.04174v1 Announce Type: cross
Abstract: We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models. We introduce the first motion-compensated tubelet codec designed for generative video models: to encode an observation, it warps its own reconstruction of the previous frame with estimated flow and stores additional multi-scale tubelets only where this warping fails. We condition video models on this codec memory, which spans the whole history, in place of dense attention over every token of every past frame. On our benchmark that jointly tests retrieval, tracking, and spatial memory with up to 60 s of context, CodecMem ranks first among 12 compressed-memory baselines with 18$\times$ fewer inference FLOPs than dense attention, surpassing it on tracking beyond the training length. It also learns the best long-context policy among world action models (WAMs) on RoboMME, enables in-context learning over multiple trials, and preserves subject consistency better than dense attention in long video generation at lower cost.
