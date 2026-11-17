---
title: "D\\'ecoupage: Directorial Audio-Visual Control for Long Multi-Shot Video Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18866"
tags: ["长视频生成", "音视频同步", "多镜头"]
---

# D\'ecoupage: Directorial Audio-Visual Control for Long Multi-Shot Video Generation

提出DECOUPAGE剧本驱动框架，解耦视觉与音频时间线，实现15至60秒多镜头音视频生成。

[阅读原文](https://arxiv.org/abs/2611.18866)

## 内容

arXiv:2611.18866v1 Announce Type: new
Abstract: In cinematic storytelling, sound and visual transitions do not always coincide in lockstep: dialogue frequently bridges across cuts to reveal reactions or introduces new scenes via J- and L-cuts, while deliberate silences pace the scene. Existing audio-visual generative frameworks, however, lack explicit mechanisms to coordinate independent visual and acoustic timing over extended horizons. As narrative duration and shot complexity scale, these systems struggle to maintain long-range dialogue pacing, often hallucinating speech during intended silences or erroneously driving mouth movements on silent listeners. To enable fine-grained cinematic control, we present DECOUPAGE, a screenplay-driven framework for long-form, multi-shot, and multi-character joint audio-video generation. Rather than coupling modality boundaries by default, DECOUPAGE uncouples generation into independently bounded visual and acoustic tracks governed by persistent character identities. DECOUPAGE builds on a joint audio-video diffusion model with dual-schedule temporal cross-attention, incorporating a directorial Lip-sync mechanism that selectively decouples speech conditioning from visual facial dynamics during off-screen dialogue. On multi-shot conversational benchmarks, DECOUPAGE achieves precise control over shot transitions, audio timing, and visibility-aware lip synchronization, directing 15- to 60-second screenplay-driven audio-video generation with multimodal coherence.
