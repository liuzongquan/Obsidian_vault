---
title: "Auditory-Feedback-Conditioned Flow TTS for Implicit Lombard Adaptation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19260"
tags: ["Flow TTS", "Lombard效应", "听觉反馈"]
---

# Auditory-Feedback-Conditioned Flow TTS for Implicit Lombard Adaptation

在Flow匹配TTS中注入信噪比与ASR反馈实现隐式Lombard效应，对未见噪声具有额外泛化收益。

[阅读原文](https://arxiv.org/abs/2611.19260)

## 内容

arXiv:2611.19260v1 Announce Type: cross
Abstract: Conventional text-to-speech (TTS) systems can lose intelligibility in noise environments because they cannot adapt to environmental changes. However, humans tend to increase their vocal efforts in noisy environments, a phenomenon known as the Lombard effect. Building on an auditory-feedback Lombard TTS, we investigate whether a pretrained Flow-based TTS can learn acoustic adaptation directly from auditory feedback without explicit prosodic control. Signal-to-noise ratio (SNR) feedback and automatic speech recognition (ASR) feedback are extracted from the noise-corrupted waveforms and injected into the Flow-matching condition for utterance refinement and causal block-level updates. We assess feedback benefits across prompting and noise conditions using plain/Lombard prompting, prompt-switching controls, and paired-finetuning. Experiments show that while finetuning provides strong robustness under in-domain conditions, auditory feedback yields additional cue-dependent benefits that generalize to unseen noise. Moreover, stronger power/F0 tracking alone does not guarantee better speech intelligibility or quality.
