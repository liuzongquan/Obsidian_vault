---
title: "V2SA-Bench: A Source-Aware Benchmark for Video-to-Spatial Audio Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40630"
tags: ["V2SA-Bench", "空间音频", "基准"]
---

# V2SA-Bench: A Source-Aware Benchmark for Video-to-Spatial Audio Generation

发布源感知视频转空间音频基准，含1274段人工标注视频与12项细粒度指标，发现模型普遍中心偏置。

[阅读原文](https://arxiv.org/abs/2611.40630)

## 内容

arXiv:2611.40630v1 Announce Type: cross
Abstract: Rapid growth in augmented and virtual reality applications has increased the focus on video-to-spatial audio generation, which conveys immersive cues about objects and their positions in space. However, evaluation efforts remain mono-centric and operate at the global-scene level rather than on individual sources. We introduce V2SA-Bench, a source-aware benchmark for video-to-spatial audio models, built on a human-annotated dataset of 1,274 videos across perspective and 360{\deg} videos, focusing on stereo and binaural audio and extending to first-order ambisonics. We define five evaluation dimensions, i.e., semantics, temporal, spatial, acoustics, and perceptual quality, with 12 fine-grained, reference-free, source-aware metrics that we show align well with human judgment. Across 13 baselines, we find that models are strongly center-biased, that spatial alignment is the largest bottleneck, and that performance drops from single to multiple sources. We further find that verifying source presence is essential and that higher perceptual quality does not imply better audio-visual alignment. We hope V2SA-Bench and its interpretable, source-aware metrics offer actionable directions for improving spatial audio generation. We will release our code and benchmark to facilitate future research.
