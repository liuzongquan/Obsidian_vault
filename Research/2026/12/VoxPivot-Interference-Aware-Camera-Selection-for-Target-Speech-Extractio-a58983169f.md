---
title: "VoxPivot: Interference-Aware Camera Selection for Target Speech Extraction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04187"
tags: ["VoxPivot", "目标说话人提取", "相机选择"]
---

# VoxPivot: Interference-Aware Camera Selection for Target Speech Extraction

VoxPivot以音视频前缀统计做因果相机选择，SI-SDRi较最佳固定视角提升0.829dB并减少有害切换。

[阅读原文](https://arxiv.org/abs/2612.04187)

## 内容

arXiv:2612.04187v1 Announce Type: new
Abstract: Audio-visual target speech extraction uses facial video to recover a designated speaker from a single-microphone mixture. Under a one-stream acquisition constraint, a system must select a camera using only the audio and current view observed so far. We show that changing the interferer can reverse which view yields better extraction, even when the target videos and extractor remain fixed. We propose VoxPivot, a causal camera-selection policy that predicts the difference in extraction quality between two views from audio-visual prefix statistics. Offline paired-view replay supplies supervision with the mixture and extractor fixed. Inference uses audio statistics, mouth motion, and their correlations, without the alternative view or future frames. Our analysis shows that outperforming the best fixed camera requires the prefix-conditional expected quality difference to take both positive and negative values; view reversals alone are insufficient. On 1,248 mixtures from held-out actors, VoxPivot improves scale-invariant signal-to-distortion ratio improvement (SI-SDRi) by 0.829 dB over the best fixed camera, recovering 94.2% of the per-mixture oracle headroom. Compared with an audio-only ridge selector, it gains 0.121 dB and reduces harmful switches from 79 to 35. The advantage persists across six actor folds and three extraction backbones.
