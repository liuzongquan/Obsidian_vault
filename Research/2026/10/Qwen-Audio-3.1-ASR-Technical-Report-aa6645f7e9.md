---
title: "Qwen-Audio-3.1-ASR Technical Report"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28711"
tags: ["Qwen-Audio", "语音识别", "说话人分离"]
---

# Qwen-Audio-3.1-ASR Technical Report

发布Qwen-Audio-3.1-ASR技术报告，支持30种语言、说话人分离转写和通用音频理解。

[阅读原文](https://arxiv.org/abs/2610.28711)

## 内容

arXiv:2610.28711v1 Announce Type: cross
Abstract: We present Qwen-Audio-3.1-ASR, a family of audio-language models that builds upon its predecesor Qwen-Audio-3.0-ASR with improved speech recognition and expanded capabilities in speaker-diarized transcription and general audio understanding. The family retains support for 30 languages and 16 Chinese dialects, together with instruction-controlled capabilities including historical-context conditioning, hierarchical hotword customization, and native transcription polishing. Speaker-diarized ASR produces structured outputs containing speaker labels, timestamps, and recognized text, maintaining consistent speaker labels across turns and the representation of overlapping speech. The general audio understanding capabilities cover audio-, speech-, and music-captioning, temporal grounding and sound event detection, as well as audio question answering and multiple-choice reasoning. These tasks broaden the application scope from recognizing spoken words to interpreting speakers, acoustic events, and their temporal relations. To accommodate different deployment requirements, the family includes variants for asynchronous file transcription, low-latency streaming, interactive voice input, and non-streaming recognition, with speaker-diarized transcription and general audio understanding available in certain variants. Evaluations span conventional ASR, multilingual and dialectal speech, speaker-diarized transcription, and general audio understanding, demonstrating the capabilities of the Qwen-Audio-3.1-ASR family across transcription and broader audio analysis tasks.
