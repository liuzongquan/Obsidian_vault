---
title: "DreamX-Creator 1.0: Democratizing Native Audio-Video Generation at 2K Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.31106"
tags: ["DreamX-Creator", "音视频生成", "2K分辨率"]
---

# DreamX-Creator 1.0: Democratizing Native Audio-Video Generation at 2K Resolution

发布DreamX-Creator 1.0，以7B生成器联合去噪音频与视频流，并配1步2K精炼管线实现原生同步音视频生成。

[阅读原文](https://arxiv.org/abs/2608.31106)

## 内容

arXiv:2608.31106v2 Announce Type: replace
Abstract: Recent video generators often omit audio or synthesize it in a separate stage, limiting reciprocal modeling of visual dynamics and acoustic events. We present DreamX-Creator 1.0, a compact native joint audio-video generation system centered on a 7B generator. Conditioned on a first frame and a text prompt, the generator jointly denoises modality-specialized audio and video streams. The streams are processed independently in the first half of the network and coupled in the latter half through Gated Cross-Modal Attention, whose token- and head-wise output gates modulate each active cross-modal attention-head output. A unified Audio-Video Data System constructs and filters temporally coherent clips, produces structured multimodal annotations, and organizes clips into capability-oriented data pools. Progressive Joint Training comprises two audio-video pre-training stages followed by High-Quality Finetuning. Audio-Video Reinforcement Learning further post-trains the generator with Modality-Aware Multimodal Feedback that routes video-, audio-, and cross-modal feedback to the corresponding streams. For high-resolution output, our Autoregressive 1-Step 2K Refinement pipeline adapts a bidirectional multi-step teacher into an autoregressive multi-step refiner and distills it into a student requiring one denoising evaluation per temporal chunk. Overall, DreamX-Creator 1.0 achieves native, synchronized audio-video generation with performance competitive with state-of-the-art open-source systems. By releasing our compact 7B generator and 2K Refiner, we seek to democratize native audio-video generation and provide an accessible foundation for future research in unified audio-video generative modeling.
