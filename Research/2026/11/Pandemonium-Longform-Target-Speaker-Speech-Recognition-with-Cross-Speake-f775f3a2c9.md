---
title: "Pandemonium: Longform Target-Speaker Speech Recognition with Cross-Speaker Interactions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10659"
tags: ["Pandemonium", "目标说话人ASR", "跨说话人注意力"]
---

# Pandemonium: Longform Target-Speaker Speech Recognition with Cross-Speaker Interactions

论文将说话人日志条件接入长音频Parakeet主干并加入跨说话人注意力，用5.4千小时伪标注数据训练，在多个会议基准取得SOTA并开源模型与数据。

[阅读原文](https://arxiv.org/abs/2611.10659)

## 内容

arXiv:2611.10659v1 Announce Type: cross
Abstract: Diarization-conditioned target-speaker ASR (TS-ASR), in particular Diarization-conditioned Whisper (DiCoW), is an accurate and data-efficient approach to multi-talker transcription. It has, however, three structural limitations: the model transcribes each speaker independently, operates on short (30 s) windows, and optimizes its diarization and TS-ASR components separately. We address the first two. We integrate the diarization conditioning into a longform Parakeet backbone (DiCoP) and add cross-speaker attention, which lets the model attend across the speaker dimension so that speakers are no longer decoded in isolation, and an STNO mask refiner that re-estimates the diarization-derived conditioning. As conversational data with genuine multi-speaker interaction is scarce, we scale training with a pseudo-labeling pipeline that mines 5.4k hours of in-the-wild multi-speaker audio from YODAS2. Combining these with synthetic and real data yields state-of-the-art results across several meeting benchmarks. We open-source the resulting models, DiCoP and Pandemonium, and the pseudo-labeled data.
